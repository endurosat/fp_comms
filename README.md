# fp-comms

Python library for EnduroSat's Function Protocol (FP), for use with
macchiato-generated Gen3 Python clients. It provides:

- FP serialization and deserialization (`fp_comms.fp_serdes`)
- `CspCanCommAgent`, a communication agent that carries FP over CSP v2 on a
  CAN bus, talking to the CAN adapter through
  [python-can](https://python-can.readthedocs.io). It needs no compiled CSP
  library and no other service.

## Install

Download the wheel from the GitHub release and install it:

```
pip install fp_comms-<version>+public-py3-none-any.whl
```

`<version>` is the release number, e.g. 2.3.0. This also installs
python-can and pydantic from PyPI.

### Windows: PEAK PCAN-USB

Install PEAK's PCAN-Basic driver from https://www.peak-system.com, plug the
adapter in, and use the `pcan` interface. The agent sets the bitrate
(default 1 Mbit/s), as it does for every python-can interface except
`socketcan`:

```python
agent = CspCanCommAgent("pcan://PCAN_USBBUS1", local_node=0x01, bitrate=1_000_000)
```

### Linux: SocketCAN

The mainline kernel driver supports PEAK adapters; no PEAK software is
needed. Set the bitrate on the interface and bring it up:

```
sudo ip link set can0 down
sudo ip link set can0 up type can bitrate 1000000
sudo ip link set can0 txqueuelen 1000
```

The longer transmit queue matters for FP messages above about 80 bytes,
which span more CAN frames than the kernel's default queue of 10 holds.

Then use the `socketcan` interface:

```python
agent = CspCanCommAgent("socketcan://can0", local_node=0x01)
```

## Quick start

`fp_ping` is the example interface from the examples archive published
next to the wheel: `ping.fidl` and the client and server generated from it.

```python
from fp_comms import CspCanAddress, CspCanCommAgent
from fp_ping import EchoRequest, fp_pingClient  # generated from ping.fidl

agent = CspCanCommAgent("socketcan://can0", local_node=0x01)  # this PC's CSP node
agent.start()
try:
    client = fp_pingClient(comm_agent=agent, default_destination=CspCanAddress(node=0x02))
    reply = client.send_req_echo(EchoRequest(seq=1, text="hello"), timeout_ms=2000)
    print(reply.echoed_seq, reply.echoed_text)
finally:
    agent.stop()
```

- FP travels as connectionless CSP packets to port 12 by default, with a
  CRC-32C trailer (`use_crc=True`, overridable per call).
- `CspCanAddress(node, port=12)` addresses a CSP node; ports are 0-63.
- The examples use CSP nodes 0x01 (this PC) and 0x02 (the echo server),
  the two addresses reserved for ground support equipment on the system CAN
  bus. Take a real node's address from that node's documentation, and never
  give the PC the address of a module on the bus: it would answer in that
  module's place.
- The board can call the PC as well: register a handler with
  `agent.register_handler(iface_id, handler)` and answer with
  `agent.send_response(...)`.
- `send_broadcast` without a destination sends to the highest address in
  the local node's subnet (the `netmask` argument, default 8).
- Wrap the agent in `RetryingCommAgent(agent, max_attempts=3)` to resend
  requests that time out.
- Handlers run on the agent's receive thread. They may call `send_response`,
  `send_broadcast` and `stop`, but not `send_request`.

## FP command IDs (`cmd_id`)

The FP header's `cmd_id` correlates a response with its request. The client
that `macchiato` generates sets it to `0` and takes no `cmd_id` argument. The
agent allocates the real id and overwrites the `0`.

`CspCanCommAgent` stamps a `uint16` on every outgoing request and
broadcast. It never stamps a response: a response echoes the id of the
request it answers. The ids come from a counter file that all fp_comms processes of one user share (see
"The shared cmd_id counter file" below).

Pin the id for specific calls, or turn allocation off, with these arguments:

```python
agent = CspCanCommAgent("socketcan://can0", local_node=0x01, manage_cmd_id=False)

with agent.fp_cmd_id(0x1234):  # works even with manage_cmd_id=False
    client.send_req_echo(request)
```

`manage_cmd_id` also takes any zero-argument callable that returns an int in
`0..0xFFFF`. `CmdIdAllocator` is a counter local to one process.

### How replies are matched

`CspCanCommAgent` matches a reply the way the C dispatcher does. A frame
settles a waiting `send_request` only if all of these hold:

1. Its frame type is exactly RESPONSE. A frame with two or more attribute
   bits (for example RESPONSE and BROADCAST) has the frame type `INVALID`. It
   never settles a waiter.
2. It comes from the node and port that the request went to.
3. It has the same `iface_id` and the same function id.
4. It has the same `cmd_id` as the request.

A frame that fails a rule is dropped with a DEBUG log line, and the call keeps
waiting until its own timeout. A response that settles no waiter never reaches
a handler. A frame whose frame type is `INVALID` is dropped and never reaches
a handler. Requests and broadcasts go to the handler as before.

With `manage_cmd_id=False`, the agent has no id of its own. Then, unless an
`fp_cmd_id(...)` block is active, rule 4 is off, and the agent matches on
rules 1 to 3. `validate_cmd_id=True` turns rule 4 on against the id that the
caller put in the frame. It matters only with `manage_cmd_id=False`. A
mismatch is dropped. It does not raise.

Stamping requires a complete FP header. A `message` shorter than
`FPHeader.SIZE` (9 bytes) raises `ValueError` from `send_request` and
`send_broadcast`, unless `manage_cmd_id=False`.

The constructor needs a usable counter file. If the file cannot be opened or
locked, it raises `CmdIdCounterError`. The agent never falls back to a counter
of its own, because other processes on the same medium would then reuse its
ids. A lock timeout after construction raises `CmdIdCounterError` too.

With managed ids, `RetryingCommAgent` gives each attempt a fresh id. A late
reply to an earlier attempt carries the old id, so the agent drops it, and the
call waits for the reply to the current attempt. If you pin the id with
`fp_cmd_id(...)`, or use `manage_cmd_id=False`, every attempt carries the same
id, and a late reply to an earlier attempt can settle the current one.

### Limits

- The id wraps after 65,536 ids per user. A collision needs a reply that is
  still outstanding (or arrives late) while the same user sends 65,536 other
  requests to the same node and function. This is not reachable over CAN.
- fp_comms 2.x processes do not use the counter file. One that runs next to a
  3.x process can still collide with it.
- Different OS users do not share a counter, and neither do processes with a
  different home directory or a different `FP_COMMS_CMD_ID_FILE`. For a bench
  that several users share, see "Sharing the counter between users".
- A home directory on NFS relies on the OS providing `flock` over NFS. Linux
  emulates it with POSIX locks. This is not tested.

### The shared cmd_id counter file (contract version 1)

The counter file is a public contract. A host that is not written in Python
can take part in the same sequence by following it. Changing any part of the
contract is a breaking change of fp_comms (a new major version) and a new
contract version.

- **Path**, first match wins: `FP_COMMS_CMD_ID_FILE` (an absolute path); on
  Windows `%LOCALAPPDATA%\fp_comms\cmd_id`; on Linux and macOS
  `~/.cache/fp_comms/cmd_id`. `$XDG_RUNTIME_DIR`, `$XDG_CACHE_HOME` and
  `~/Library/Caches` are not used.
  - An empty `FP_COMMS_CMD_ID_FILE` counts as unset.
  - A relative `FP_COMMS_CMD_ID_FILE` is an error.
  - A missing `%LOCALAPPDATA%` is an error, not a fallback to another path.
  - `~` is `$HOME`, or the home directory of the passwd entry if `$HOME` is
    not set (what Python's `Path.home()` returns).
- **Content:** the next id to hand out, as ASCII decimal `0..65535` followed by
  `\n`. A reader accepts surrounding whitespace and leading zeros (`007`
  reads as 7). A missing or empty file means
  `0`. Any other content means `0`, and the writer replaces it. fp_comms logs
  one warning per path and process for such content.
- **One allocation:** open the file read-write (create it if it is missing);
  take an exclusive lock; read the whole file; write the next value
  `(value + 1) & 0xFFFF` from offset 0 and truncate the file to it; release the
  lock; close the file. The allocated id is `value`. Do not hold the lock for
  anything else. Write in place on the locked descriptor. Never write a
  temporary file and rename it over the counter file, and never delete the
  file: a rename replaces the inode, and the lock then excludes nothing.
- **Lock on Linux and macOS:** `flock(fd, LOCK_EX)` on the whole file. Do not
  use `fcntl(F_SETLK)` or `lockf`: on Linux they do not exclude `flock` locks,
  so a host that uses them does not take part in the protocol.
- **Lock on Windows:** an exclusive byte-range lock on byte 0, length 1
  (`LockFileEx`, or `msvcrt.locking(fd, LK_NBLCK, 1)` with the file position
  at 0). Windows byte-range locks are mandatory, so a host must hold the lock
  to read the file too. Unlock from offset 0. Open the file with
  `FILE_SHARE_READ | FILE_SHARE_WRITE` and never deny sharing: a host that
  opens it with `FileShare.None` (the .NET default for read-write) or with
  `dwShareMode=0` makes every other open fail with a sharing violation.
- **Wait:** a host waits at most 2 s for the lock. fp_comms tries without
  blocking and retries every 1 ms. After 2 s the allocation raises
  `CmdIdCounterError`. Nothing is sent, and there is no fallback to another
  counter. The lock is held for microseconds, so a 2 s wait means that a
  process holding it is stopped (a debugger, a suspended job) or that the file
  system does not support the lock. The operating system releases the lock of
  a process that exits.

A Python host that already depends on fp_comms joins the sequence by calling
the allocator instead of implementing the protocol again. `SharedCmdIdAllocator`,
`CmdIdCounterError` and `fp_comms.cmd_id.default_counter_path()` are public
API in every edition:

```python
from fp_comms import SharedCmdIdAllocator
from fp_comms.cmd_id import default_counter_path

path, override = default_counter_path()
next_cmd_id = SharedCmdIdAllocator(path, override=override)
cmd_id = next_cmd_id()  # 0..65535, raises CmdIdCounterError on failure
```

The file's directory and the file are created on first use. On the default
path, the directory gets mode `0o700` and the file `0o600`. On a path from
`FP_COMMS_CMD_ID_FILE`, the directory gets `0o777` and the file `0o666`, both
reduced by the umask. fp_comms never changes the mode, owner or access list of
a file or directory that exists already.

`CmdIdCounterError` is a subclass of `OSError`. Its message names the path.
When access is denied, it says that every user who shares the file needs read
and write access, and names `FP_COMMS_CMD_ID_FILE`.

### Sharing the counter between users (bench setup)

Each OS user has their own counter by default. On a bench PC, a CI runner job
(a service account) and an engineer's interactive script can drive the same
channel. They are two users, so they hold two counters, and their ids can
collide. Put one counter file at a shared path and set `FP_COMMS_CMD_ID_FILE`
to it for every user that drives the channel.

Create the directory and the file once, as an administrator, so that every
user of the bench can read and write the file.

```sh
# Linux, once, as root: every user of the bench is in group fpbench
install -d -m 2775 -g fpbench /var/lib/fp_comms
install -m 0660 -g fpbench /dev/null /var/lib/fp_comms/cmd_id
# each user, and the CI runner service's environment:
export FP_COMMS_CMD_ID_FILE=/var/lib/fp_comms/cmd_id
```

```powershell
# Windows, once, as administrator
New-Item -ItemType Directory C:\ProgramData\fp_comms
New-Item -ItemType File C:\ProgramData\fp_comms\cmd_id
icacls C:\ProgramData\fp_comms\cmd_id /grant "*S-1-5-32-545:M"
[Environment]::SetEnvironmentVariable("FP_COMMS_CMD_ID_FILE", "C:\ProgramData\fp_comms\cmd_id", "Machine")
```

A CI runner service does not read a user's shell profile. Set the variable
in the service's own environment, not only as a job variable.
A service sees a new Machine-level variable only after a reboot, not after a
service restart.

## Examples

The examples archive (`fp_comms-examples-<version>+public.zip`) holds an FP echo
client and server and a CSP ping, with a README that lists every command
and its expected output. They run without hardware on python-can's virtual
bus, on a Linux `vcan` interface, or on a real CAN bus.

## License

The fp_comms wheel and the examples are available under the EnduroSat Software
License, version 1.0, see `LICENSE`. It allows use, modification and
distribution, including commercial use, but not publishing a rebranded copy of
the software. python-can is a separate package under the LGPL-3.0.
