# DexHand021Pro EtherCAT SDK — Python User Interface Documentation

> Chinese: [README.md](README.md)

| **Item**                     | **Content**                                                          |
| ---------------------------- | -------------------------------------------------------------------- |
| Document version             | 1.0.2                                                                |
| Document date                | 2026-12-09                                                           |
| Python SDK version           | `dexhand.__version__`, currently `"1.0.2"`                           |
| Native SDK version           | `dexhand.native_version()`, currently `"1.0.4"`                      |
| Native interface version (C ABI) | `dexhand.native_abi_version()`, currently `2`                    |
| Product                      | DexHand021Pro                                                        |
| Firmware                     | Hand-board EC app ≥ V1.1; CTRL app ≥ V1.2.0                          |
| Transport                    | EtherCAT (SOEM; Windows `dexhandpro.dll` / Linux `libdexhandpro.so`) |
| Supported platforms          | Windows 10/11 x64; Ubuntu 22.04/24.04 x86_64; 64-bit Python 3.8+     |

## Contents

1. [Document Description](#1-document-description)
2. [Runtime Environment and Installation](#2-runtime-environment-and-installation)
3. [Quick Start](#3-quick-start)
4. [Instance Creation and Connection](#4-instance-creation-and-connection)
5. [Status and Callbacks](#5-status-and-callbacks)
6. [Control Modes](#6-control-modes)
7. [Joint Control](#7-joint-control)
8. [Pusher Control](#8-pusher-control)
9. [Device Information and Temperature](#9-device-information-and-temperature)
10. [Tactile](#10-tactile)
11. [Diagnostics and Errors](#11-diagnostics-and-errors)
12. [Device Operations](#12-device-operations)
13. [Types and Enum Reference](#13-types-and-enum-reference)
14. [Safety Notes](#14-safety-notes)
15. [Known Limitations](#15-known-limitations)
16. [FAQ](#16-faq)
17. [Units](#17-units)
18. [Document Revision History](#18-document-revision-history)

---

## 1. Document Description

This document describes the public classes, functions, enums, data classes,
exceptions and usage constraints of the `dexhand` module, for developers using
the DexHand021Pro Python SDK.

The Python SDK communicates with the hand through the bundled native library
(Windows `dexhandpro.dll` / Linux `libdexhandpro.so`). The interface layer is
pure Python (ctypes) and requires no compilation; the native library is shipped
with the SDK.

```python
import dexhand
from dexhand import DexHandPro, ControlMode, JointId, JointTarget
```

The exported symbols are listed in `dexhand.__all__`.

### 1.1 Calling Conventions

- **Action methods** (`connect`, `set_*`, `move_*`, `restart_*`, etc.) return
  `None` on success and raise `DexHandError` on failure. `connect()` is the
  exception: it returns `self` to allow chaining.
- **Read methods** (`get_*`, `read_*`) return a data object on success and raise
  `DexHandError` on failure.
  - `get_hand_status()` and `get_tactile()` return `None` when no data is
    available yet instead of raising.
- **Status properties** (`connected`, `available`, `listening`, `pusher_count`,
  `product_type`) return safe defaults after the instance is closed and never
  raise.
- **Enums** are `IntEnum` values; they can be compared directly with integers
  and used as list indices.
- **Data classes** are `dataclass` types with `snake_case` fields.
- See [section 17](#17-units) for unit conventions.

### 1.2 Version Functions

```python
dexhand.__version__           # Python SDK version, str
dexhand.native_version()      # native library version, str
dexhand.native_abi_version()  # native interface version (C ABI), int
dexhand.version_info()        # "python=1.0.2 native=1.0.4 abi=2"
```

Loading raises `DexHandLibraryError` when the native ABI version does not match
the Python binding, or when the native SDK version is older than 1.0.4.

`dexhand` is distributed as a source directory and is not installed through
pip; `__version__` is the version of the Python binding and is numbered
independently of the native SDK.

```python
import dexhand

print(dexhand.version_info())
if dexhand.native_abi_version() != 2:
    raise RuntimeError("unsupported native library ABI")
```

---

## 2. Runtime Environment and Installation

### 2.1 Requirements

| **Item**           | **Requirement**                                                                              |
| ------------------ | -------------------------------------------------------------------------------------------- |
| Operating system   | Windows 10/11 x64; Ubuntu 22.04/24.04 x86_64                                                 |
| Python             | **64-bit** Python 3.8 or later                                                               |
| Native library     | Windows `dexhandpro.dll`, Linux `libdexhandpro.so` (bundled, x64 Release)                    |
| Network dependency | Windows: Npcap (installed separately, not bundled); Linux: none                              |
| Runtime library    | Windows: Microsoft Visual C++ 2015–2022 x64 Redistributable; Linux: `libstdc++` (system)     |

On Windows, make sure that:

- Npcap is installed with **WinPcap API-compatible mode** enabled.
- Microsoft Visual C++ 2015–2022 x64 Redistributable is installed.
- **64-bit** Python is used. A 32-bit interpreter cannot load the x64
  `dexhandpro.dll`.
- By default Npcap allows only administrators to access adapters, so programs
  usually need to run with **administrator privileges**.
- `wpcap.dll` is delay-loaded: without Npcap, `dexhandpro.dll` still loads, but
  adapter scanning returns an empty list and connect raises `DEPENDENCY_MISSING`.
  Install Npcap and retry.
- If adapter scanning is empty or connections become intermittent after a system
  update (Windows feature update or vendor driver update), the Npcap
  installation is usually corrupted. Reinstall Npcap and restart the computer
  (see [16.1](#161-native-library-load-failures)).

On Linux, make sure that:

- **64-bit** Python (x86_64) is used.
- Adapter access requires root or the `CAP_NET_RAW` capability. Granting the
  capability to the Python interpreter only is recommended:

  ```bash
  sudo setcap cap_net_raw+ep "$(readlink -f "$(command -v python3)")"
  ```

  Alternatively, run as root.

### 2.2 Release Package Layout

```text
DexProEC_SDK_Python/
├── README.md
├── README.en.md
├── dexhand/
│   ├── __init__.py       # public exports
│   ├── dexhand.py        # DexHandPro, scan_*, version functions
│   ├── _capi.py          # ctypes structs, native library loading, argtypes
│   └── _types.py         # enums, data classes, exceptions, conversions
├── examples/
│   ├── scan.py           # list adapters, mark those with slaves
│   ├── status_poll.py    # hand info + joint angle polling
│   ├── device_info.py    # EC / CTRL device information
│   ├── tactile.py        # tactile polling
│   ├── pusher.py         # pusher motion
│   └── move_joint.py     # single-joint motion
└── libs/
    ├── windows/
    │   └── dexhandpro.dll
    └── linux/
        └── libdexhandpro.so
```

The release is provided as a **source directory**. `dexhand/` and `libs/` must
keep their relative positions; do not copy the `dexhand/` directory alone, or
the native library cannot be found at runtime. Add the SDK root directory to
`sys.path`:

```python
import sys
from pathlib import Path

sys.path.insert(0, str(Path(r"C:\path\to\DexProEC_SDK_Python")))  # Linux: "/opt/dexhand/DexProEC_SDK_Python"
import dexhand
```

You can also set `PYTHONPATH`, or copy/link the whole SDK directory (containing
at least `dexhand/` and `libs/`) into your project. The scripts under
`examples/` already handle this path and can be run directly.

### 2.3 Native Library Lookup Order

`dexhand` searches for the native library in this order:

1. The full path given by the `DEXHANDPRO_LIB` or `DEXHANDPRO_DLL` environment
   variable (`DEXHANDPRO_LIB` takes precedence; `DEXHANDPRO_DLL` is kept for
   compatibility with older scripts).
2. Under the package directory or up to 4 parent directories:
   - Windows: `libs/windows/dexhandpro.dll`,
     `build/x64-release/bin/Release/dexhandpro.dll`,
     `build/x64-debug/bin/Debug/dexhandpro.dll`
   - Linux: `libs/linux/libdexhandpro.so`,
     `build/linux-release/bin/Release/libdexhandpro.so`,
     `build/linux-relwithdebinfo/bin/RelWithDebInfo/libdexhandpro.so`,
     `build/linux-debug/bin/Debug/libdexhandpro.so`
3. The operating system's default library search path (Windows DLL search path;
   Linux `ldconfig` cache and `LD_LIBRARY_PATH`).

Using the bundled native library is recommended. To point to a different
location:

```powershell
$env:DEXHANDPRO_LIB = "D:\path\to\Release\dexhandpro.dll"
```

```bash
export DEXHANDPRO_LIB=/opt/dexhand/libs/libdexhandpro.so
```

Notes:

- `DexHandLibraryError` is raised when loading fails, when the native ABI
  version does not match, or when the native SDK version is older than 1.0.4.
  The exception message includes hints for permission and dependency checks.
- Missing Npcap does not prevent the native library from loading (`wpcap.dll`
  is delay-loaded); scanning returns an empty list and connect raises
  `DEPENDENCY_MISSING`.

---

## 3. Quick Start

### 3.1 Step 1: Find the Adapter

```powershell
# Windows
python examples/scan.py
```

```bash
# Linux
python3 examples/scan.py
```

The adapter whose `EtherCAT` column is `yes` is usable; its `interface` name is
used by all subsequent examples:

```text
# Windows
interface                                            description                                    EtherCAT
\Device\NPF_{EAD2C5A0-...}                           Intel(R) Ethernet Connection (24) I219-V       yes

# Linux
interface                                            description                                    EtherCAT
eth1                                                 Intel(R) I210 Gigabit Network Connection        yes
```

When no slaves are detected, the script exits with a non-zero code and reminds
you to check power, cabling and adapter access permissions (Npcap /
administrator privileges on Windows; root or `CAP_NET_RAW` on Linux).

### 3.2 Read Status

```python
import time
from dexhand import DexHandPro, JointId, scan_dex_interfaces

interfaces = scan_dex_interfaces()
if not interfaces:
    raise SystemExit("no interface with EtherCAT slaves found")

with DexHandPro(interfaces[0].name) as hand:
    try:
        hand.connect()

        status = None
        for _ in range(50):
            status = hand.get_hand_status()
            if status is not None:
                break
            time.sleep(0.1)

        if status is None:
            raise RuntimeError("no status snapshot")

        print(status.side.name)
        print(status.joints[JointId.THUMB_DIST].angle / 100.0)   # 0.01° → °
    finally:
        hand.disconnect()
```

### 3.3 Joint Motion

See `examples/move_joint.py` for a complete example. The core flow (imports and
connection code omitted):

```python
hand.set_control_mode(ControlMode.JOINT_POS)
hand.move_joint(JointId.INDEX_DIST_COUPLED, JointTarget(
    target_deg=current_deg + 10.0,
    speed_rpm=10000,
    current_ma=70,
    kp=464,
    kd=0,
    enable=True,
))
```

> **Motion commands drive real hardware.** Before running, make sure there are
> no obstacles around the hand and that `hand.emergency_stop()` is ready.

### 3.4 Examples

| **File**         | **Purpose**                                                | **Drives hardware** |
| ---------------- | ---------------------------------------------------------- | ------------------- |
| `scan.py`        | List adapters and mark those with EtherCAT slaves          | No                  |
| `status_poll.py` | Poll hand info, EC firmware versions, diagnostics and joint angles | No          |
| `device_info.py` | EC board / CTRL device information, serial numbers, temperature | No              |
| `tactile.py`     | Poll tactile regions                                       | No                  |
| `pusher.py`      | Move a pusher forward 1 mm, return and disable             | Yes                 |
| `move_joint.py`  | Move one joint +10° and read back the angle                | Yes                 |

All examples accept an explicit adapter; when omitted, they automatically
select the only adapter with slaves:

```powershell
# Windows
python examples/status_poll.py "\Device\NPF_{EAD2C5A0-...}"
```

```bash
# Linux
python3 examples/status_poll.py eth1
```

### 3.5 Initialization Order

```text
scan_interfaces / scan_dex_interfaces
  → DexHandPro(if_name)
  → connect
  → set_control_mode
  → set_hand_command / move_joint          (hand control)
    set_pusher_command / move_pusher       (pusher control)
  → get_hand_status / set_status_callback  (hand status)
    get_pusher_status                      (pusher status)
  → emergency_stop                         (when needed)
  → disconnect
  → close
```

---

## 4. Instance Creation and Connection

### 4.1 scan_interfaces and scan_dex_interfaces

```python
def scan_interfaces(
    adapter: AdapterType = AdapterType.EC_SOEM,
    only_with_slaves: bool = False,
) -> List[InterfaceInfo]: ...

def scan_dex_interfaces(
    adapter: AdapterType = AdapterType.EC_SOEM,
) -> List[InterfaceInfo]: ...
```

- `scan_interfaces()` lists all available adapters in the system.
- `scan_dex_interfaces()` returns only adapters where EtherCAT slaves were
  detected; it is equivalent to `scan_interfaces(adapter, only_with_slaves=True)`.

Both return a list of `InterfaceInfo`; the list is empty when nothing is found.

| **InterfaceInfo field** | **Type** | **Description**                             |
| ----------------------- | -------- | ------------------------------------------- |
| `name`                  | `str`    | Adapter name, used to construct `DexHandPro` |
| `description`           | `str`    | Physical adapter description                |

### 4.2 DexHandPro Constructor

```python
class DexHandPro:
    def __init__(
        self,
        if_name: str,
        adapter: AdapterType = AdapterType.EC_SOEM,
    ) -> None: ...
```

Creates an instance bound to the given adapter. The instance is not connected
after construction; call `connect()`.

| **Exception**          | **Condition**                                   |
| ---------------------- | ----------------------------------------------- |
| `ValueError`           | `if_name` is empty                              |
| `DexHandError`         | Native instance creation failed                 |
| `DexHandLibraryError`  | Native library cannot be loaded or version mismatch |

### 4.3 connect

```python
def connect(self, listen: bool = True) -> "DexHandPro": ...
```

Establishes the full control connection:

1. Open the adapter, scan and configure the hand and pushers;
2. Enter OPERATIONAL, confirm that all slaves are ready and process data is
   stable;
3. Start the background PDO thread and begin exchanging status and command
   frames.

| **Parameter** | **Type** | **Description**                                                        |
| ------------- | -------- | ---------------------------------------------------------------------- |
| `listen`      | `bool`   | Whether status callbacks are initially allowed; PDO and snapshots always run |

Returns `self`. On failure it raises `DexHandError`; read `error_code` /
`error_message` for the reason.

Notes:

- `connect()` is a blocking call and may take several seconds while the bus is
  configured.
- Do not call `connect()` from a callback thread.
- The control connection accepts only the V1.1 hand-board PDO layout;
  a V1.0 board returns `FIRMWARE_UPGRADE_REQUIRED`.
- `listen=True` only permits reporting; a callback must still be registered with
  `set_status_callback()`.

### 4.4 disconnect and close

```python
def disconnect(self) -> None: ...
def close(self) -> None: ...
```

`disconnect()` closes the current control connection:

- Clears the command slots and disables all joints;
- Stops the PDO thread;
- Closes the adapter and releases the network interface.

After disconnecting, `connect()` can be called again.

`close()` clears callbacks and releases the native instance:

- It is safe to call more than once;
- An active connection is released as well, but an explicit `disconnect()`
  first is still recommended;
- After closing, most methods raise `DexHandError` and status properties return
  safe defaults.

### 4.5 Context Manager

```python
def __enter__(self) -> "DexHandPro": ...
def __exit__(self, exc_type, exc_value, traceback) -> None: ...
```

The context manager only handles **resource release**:

- `__enter__` returns the instance itself and does **not** connect
  automatically; `connect()` must still be called explicitly;
- `__exit__` calls `close()`, even if the block raised an exception.

`close()` disconnects an active connection automatically, so the simplest form
is:

```python
with DexHandPro(if_name) as hand:
    hand.connect()
    ...
    # Leaving the with block calls close(), which also disconnects
```

To control the disconnect timing explicitly, call `disconnect()` in `finally`:

```python
with DexHandPro(if_name) as hand:
    try:
        hand.connect()
        ...
    finally:
        hand.disconnect()
```

Both forms have the same effect; the explicit `disconnect()` only makes the
disconnect visible in the code, which helps reading and troubleshooting.

### 4.6 Status Properties

| **Property**   | **Type**      | **Description**                                |
| -------------- | ------------- | ---------------------------------------------- |
| `if_name`      | `str`         | Adapter name bound to the instance             |
| `connected`    | `bool`        | Whether a control connection is active         |
| `available`    | `bool`        | Whether the native adapter is open             |
| `listening`    | `bool`        | Whether status callbacks are enabled           |
| `product_type` | `ProductType` | Product type; `UNSUPPORTED` after close        |

These properties are read-only; after close, `connected`, `available` and
`listening` are all `False`.

### 4.7 get_hand_info

```python
def get_hand_info(self) -> HandInfo: ...
```

Returns the topology information cached at connect time without communicating
with the hand.

```python
@dataclass
class HandInfo:
    side: HandSide
    module_count: int
    pusher_count: int
    modules: List[ModuleInfo]
    pushers: List[PusherInfo]
```

| **Field**      | **Type**           | **Description**                          |
| -------------- | ------------------ | ---------------------------------------- |
| `side`         | `HandSide`         | Left / right / unknown                   |
| `module_count` | `int`              | Number of hand boards (max 2)            |
| `pusher_count` | `int`              | Number of pushers (max 2)                |
| `modules`      | `List[ModuleInfo]` | Hand-board info, length equals `module_count` |
| `pushers`      | `List[PusherInfo]` | Pusher info, length equals `pusher_count` |

`ModuleInfo`:

| **Field** | **Type**     | **Description**   |
| --------- | ------------ | ----------------- |
| `module`  | `HandModule` | Hand-board role   |
| `version` | `PdoVersion` | PDO version       |
| `op`      | `bool`       | Whether the slave is in OP |

`PusherInfo`:

| **Field**          | **Type**   | **Description**                  |
| ------------------ | ---------- | -------------------------------- |
| `id`               | `PusherId` | Pusher index                     |
| `op`               | `bool`     | Whether the slave is in OP       |
| `has_force_sensor` | `bool`     | Whether a force sensor is mapped |

---

## 5. Status and Callbacks

### 5.1 set_status_callback

```python
def set_status_callback(
    self,
    callback: Optional[Callable[[StatusSnapshot], None]],
) -> None: ...
```

Registers or clears the status callback. Pass `None` to clear it.

Notes:

- Registering a callback does not start reporting by itself; it still requires
  `connect(listen=True)` (the default), or `listen(True)` /
  `set_realtime_response(rate, True)`.
- The callback runs on the SDK's PDO thread and must be kept short.
- Do not block in the callback, do not call `connect()` / `disconnect()`, and do
  not call device-information APIs.
- Exceptions raised in the callback are caught and printed; they are not
  propagated into the SDK.
- Do not perform time-consuming work in the callback. The callback can be used
  only to capture data and the data can be processed outside.
- Python callbacks must acquire the GIL; high-frequency callbacks add overhead.
  Polling `get_hand_status()` is usually more suitable.

```python
def on_status(status):
    print(status.joints[0].angle / 100.0)

hand.set_status_callback(on_status)
```

### 5.2 set_error_callback

```python
def set_error_callback(
    self,
    callback: Optional[Callable[[ErrorInfo], None]],
) -> None: ...
```

Registers or clears the error callback. The argument is an `ErrorInfo` (see
[11.7](#117-errorinfo)). It runs on the thread that detected the error and must
be kept short.

### 5.3 get_hand_status

```python
def get_hand_status(self) -> Optional[StatusSnapshot]: ...
```

Returns the latest status snapshot; returns `None` until the first PDO frame is
received.

- Disabling status callbacks does not affect the PDO thread (callbacks are
  simply not invoked) nor snapshot updates.
- After `connect()` returns, the PDO thread needs a few cycles to produce the
  first frame; polling is recommended.

### 5.4 set_realtime_response and listen

```python
def set_realtime_response(self, rate_hz: int, enable: bool = True) -> None: ...
def listen(self, enable: bool = True) -> None: ...
```

Both share the **same callback switch**; the last call wins. The callback rate
is not changed by `listen()`.

| **API**                                  | **Effect**                                              |
| ---------------------------------------- | ------------------------------------------------------- |
| `set_realtime_response(rate_hz, enable)` | Sets the callback rate (internally clamped to 100–1000 Hz) and enables/disables callbacks |
| `listen(enable)`                         | Only enables/disables callbacks, keeping the configured rate |
| `listening` property                     | Returns whether callbacks are currently enabled         |

Disabling callbacks does not stop the PDO thread or snapshot updates.

### 5.5 StatusSnapshot

```python
@dataclass
class StatusSnapshot:
    receive_timestamp: int      # steady_clock microseconds
    side: HandSide
    joints: List[JointState]    # always 16 items, indexed by JointId
```

| **Field**           | **Type**           | **Description**                                   |
| ------------------- | ------------------ | ------------------------------------------------- |
| `receive_timestamp` | `int`              | Time the master received the frame, steady_clock microseconds |
| `side`              | `HandSide`         | Left / right / unknown                            |
| `joints`            | `List[JointState]` | 16 semantic joint states, indexed by `JointId`    |

```python
state = status.joints[JointId.INDEX_PROX_FLEX]
print(state.angle / 100.0)
```

### 5.6 JointState

| **Field**              | **Type** | **Description**                                   |
| ---------------------- | -------- | ------------------------------------------------- |
| `online`               | `bool`   | Joint is online                                   |
| `over_current`         | `bool`   | Over-current flag                                 |
| `over_temp`            | `bool`   | Over-temperature flag                             |
| `hall_fault`           | `bool`   | Hall fault                                        |
| `stall`                | `bool`   | Stall                                             |
| `angle_error`          | `bool`   | Angle error                                       |
| `angle`                | `int`    | Semantic joint angle, 0.01°                       |
| `velocity`             | `int`    | Motor speed, rpm                                  |
| `current`              | `int`    | Motor current, mA                                 |
| `hall`                 | `int`    | Hall value                                        |
| `angle_primary`        | `int`    | Ang0, 0.01°                                       |
| `angle_follower`       | `int`    | Ang1, 0.01°; valid only on joints with a second sensor |
| `has_follower`         | `bool`   | Whether a second angle sensor exists              |
| `angle_error_primary`  | `bool`   | Ang0 angle error                                  |
| `angle_error_follower` | `bool`   | Ang1 angle error                                  |

Only the distal coupled joints of the four fingers have dual angle sensors;
`angle_follower` is valid only for those four joints.

---

## 6. Control Modes

### 6.1 ControlMode

```python
class ControlMode(IntEnum):
    ZERO_TORQUE = 0x00
    JOINT_POS = 0x04
    THREE_LOOP = 0x06
    MIT = 0x07
```

| **Mode**      | **Description**                                |
| ------------- | ---------------------------------------------- |
| `ZERO_TORQUE` | Zero-torque mode; joints cannot be enabled     |
| `JOINT_POS`   | Joint position mode                            |
| `THREE_LOOP`  | Three-loop mode                                |
| `MIT`         | MIT control mode; `kp` / `kd` are set per joint |

The control mode is **whole-hand**: both hand boards use the same mode.

### 6.2 set_control_mode and get_control_mode

```python
def set_control_mode(self, mode: ControlMode, force: bool = False) -> None: ...
def get_control_mode(self) -> ControlMode: ...
```

| **Parameter** | **Type**      | **Description**                                  |
| ------------- | ------------- | ------------------------------------------------ |
| `mode`        | `ControlMode` | Target mode                                      |
| `force`       | `bool`        | When `True`, disable all joints before switching |

- If joints are enabled and the mode differs, `force=False` raises
  `MODE_CONFLICT`.
- Enabling joints in `ZERO_TORQUE` raises `MODE_NOT_SET`.

---

## 7. Joint Control

### 7.1 JointId

```python
class JointId(IntEnum):
    THUMB_DIST = 0
    THUMB_MIDD = 1
    THUMB_PROX_SWNG = 2
    THUMB_PROX_FLEX = 3

    INDEX_PROX_SWNG = 4
    INDEX_PROX_FLEX = 5
    INDEX_DIST_COUPLED = 6

    MIDDLE_PROX_SWNG = 7
    MIDDLE_PROX_FLEX = 8
    MIDDLE_DIST_COUPLED = 9

    RING_PROX_SWNG = 10
    RING_PROX_FLEX = 11
    RING_DIST_COUPLED = 12

    LITTLE_PROX_SWNG = 13
    LITTLE_PROX_FLEX = 14
    LITTLE_DIST_COUPLED = 15

    COUNT = 16
```

| **Joint**             | **Description**          | **Angle range (°)** | **Coupled partner** |
| --------------------- | ------------------------ | ------------------- | ------------------- |
| `THUMB_DIST`          | Thumb distal             | -16 to 86           | —                   |
| `THUMB_MIDD`          | Thumb middle             | -16 to 86           | —                   |
| `THUMB_PROX_SWNG`     | Thumb proximal swing     | 3 to 86             | `THUMB_PROX_FLEX`   |
| `THUMB_PROX_FLEX`     | Thumb proximal flex      | -16 to 80           | `THUMB_PROX_SWNG`   |
| `INDEX_PROX_SWNG`     | Index proximal swing     | -6 to 25            | `INDEX_PROX_FLEX`   |
| `INDEX_PROX_FLEX`     | Index proximal flex      | -3 to 81            | `INDEX_PROX_SWNG`   |
| `INDEX_DIST_COUPLED`  | Index distal coupled     | -6 to 172           | —                   |
| `MIDDLE_PROX_SWNG`    | Middle proximal swing    | -25 to 25           | `MIDDLE_PROX_FLEX`  |
| `MIDDLE_PROX_FLEX`    | Middle proximal flex     | -3 to 81            | `MIDDLE_PROX_SWNG`  |
| `MIDDLE_DIST_COUPLED` | Middle distal coupled    | -6 to 172           | —                   |
| `RING_PROX_SWNG`      | Ring proximal swing      | -25 to 6            | `RING_PROX_FLEX`    |
| `RING_PROX_FLEX`      | Ring proximal flex       | -3 to 81            | `RING_PROX_SWNG`    |
| `RING_DIST_COUPLED`   | Ring distal coupled      | -6 to 172           | —                   |
| `LITTLE_PROX_SWNG`    | Little proximal swing    | -25 to 4            | `LITTLE_PROX_FLEX`  |
| `LITTLE_PROX_FLEX`    | Little proximal flex     | -3 to 81            | `LITTLE_PROX_SWNG`  |
| `LITTLE_DIST_COUPLED` | Little distal coupled    | -6 to 172           | —                   |

The angle of a distal coupled joint (`*_DIST_COUPLED`) is the sum of two angle
sensor readings and is still controlled as a single target value.

Notes:

- `JointId.COUNT` is only a count sentinel, not a valid joint, and must not be
  passed to `move_joint()`.

### 7.2 JointTarget

```python
@dataclass
class JointTarget:
    target_deg: float = 0.0
    speed_rpm: int = 0
    current_ma: int = 0
    kp: int = 0
    kd: int = 0
    enable: bool = False
```

| **Field**    | **Type** | **Description**      | **Valid range (protocol)**                                    |
| ------------ | -------- | -------------------- | ------------------------------------------------------------- |
| `target_deg` | `float`  | Target angle, degrees | Per joint angle range, see [7.1](#71-jointid)                |
| `speed_rpm`  | `int`    | Target speed, rpm    | Thumb 0–15000; four fingers 0–25000; negative values allowed in MIT (reverse) |
| `current_ma` | `int`    | Current limit, mA    | Non-MIT: 0–120; MIT: -120–120 (negative is reverse)           |
| `kp`         | `int`    | MIT position gain    | -32768 to 32767                                               |
| `kd`         | `int`    | MIT damping gain     | -32768 to 32767                                               |
| `enable`     | `bool`   | Whether to enable the joint | `True` / `False`                                       |

Notes:

- Below 50 mA a motor may fail to start; 50 mA is sufficient for normal
  operation. The current setting of a coupled joint also affects its partner.
- The Python layer performs no extra validation. The native SDK clamps target
  angles, speed and current to the ranges in [7.1](#71-jointid) /
  [7.2](#72-jointtarget) before sending.

### 7.3 HandCommand

```python
@dataclass
class HandCommand:
    joints: List[JointTarget]   # 16 items by default
```

`joints` is indexed by `JointId`; when fewer than 16 items are supplied, the
missing entries use default values.

### 7.4 set_hand_command and get_hand_command

```python
def set_hand_command(self, command: HandCommand) -> None: ...
def get_hand_command(self) -> HandCommand: ...
```

`set_hand_command()` is applied as a **whole frame**: joints with
`enable=False` are disabled even if a previous command enabled them.

`get_hand_command()` returns the most recently accepted whole-hand command;
`joints` always contains 16 items.

### 7.5 move_joint

```python
def move_joint(
    self,
    joint: JointId,
    target: JointTarget,
    coupled_target: Optional[JointTarget] = None,
) -> None: ...
```

Updates one joint only; all other joints keep their existing commands.

| **Parameter**    | **Type**                | **Description**                                             |
| ---------------- | ----------------------- | ----------------------------------------------------------- |
| `joint`          | `JointId`               | Target joint                                                |
| `target`         | `JointTarget`           | New target for this joint                                   |
| `coupled_target` | `Optional[JointTarget]` | Target of the coupled partner; required only for coupled joints in MIT |

Coupling rules:

| **Control mode**           | **coupled_target** | **Description**                                  |
| -------------------------- | ------------------ | ------------------------------------------------ |
| `JOINT_POS` / `THREE_LOOP` | Must be `None`     | The SDK keeps the coupled partner at its current angle |
| `MIT` (coupled joint)      | Must be provided   | The partner's `kp` / `kd` apply independently    |
| `MIT` (non-coupled joint)  | Pass `None`        | Normal single-joint update                       |

On failure it raises `DexHandError`, for example when `coupled_target` is passed
in a non-MIT mode, when a coupled joint is missing its partner target in MIT,
or when the joint is not enabled.

Updating a coupled joint in MIT:

```python
hand.set_control_mode(ControlMode.MIT, force=True)
hand.move_joint(
    JointId.INDEX_PROX_FLEX,
    JointTarget(target_deg=30.0, kp=464, kd=10, enable=True),
    JointTarget(target_deg=0.0, kp=464, kd=10, enable=True),
)
```

### 7.6 reset_joints

```python
def reset_joints(self) -> None: ...
```

Using the current control mode, sets all joint targets to 0 and enables them;
speed, current, `kp` and `kd` keep their current values.

Raises `MODE_NOT_SET` in `ZERO_TORQUE` mode.

### 7.7 emergency_stop

```python
def emergency_stop(self) -> None: ...
```

Switches to zero-torque mode and clears the command slots:

- All joints are disabled;
- The connection is not closed, and commands can be sent again afterwards.

---

## 8. Pusher Control

### 8.1 PusherId

```python
class PusherId(IntEnum):
    PUSHER0 = 0
    PUSHER1 = 1
    COUNT = 2
```

The pusher near the thumb side is `PUSHER0`; the other one is `PUSHER1`.
`COUNT` is only a count sentinel and must not be passed to pusher APIs.

### 8.2 PusherState

```python
@dataclass
class PusherState:
    online: bool
    enabled: bool
    fault: bool
    target_reached: bool
    mapped: int
    mode: PusherMode
    mode_raw: int
    pos: int
    vel: int
    torque: int
    current: int
    force: int
    dc_link_voltage: int
    following_error: int
    error_code: int
    alarm_bits: int
    drive_temp: List[int]
    motor_temp: List[int]

    def has(self, field: PusherField) -> bool: ...
```

| **Field**         | **Type**     | **Description**                                                |
| ----------------- | ------------ | -------------------------------------------------------------- |
| `online`          | `bool`       | PDO data for this pusher has been received                     |
| `enabled`         | `bool`       | Drive is in Operation Enabled                                  |
| `fault`           | `bool`       | Drive fault bit                                                |
| `target_reached`  | `bool`       | Raw DS402 status word bit 10; not all drives set it (see below) |
| `mapped`          | `int`        | Bitmap of mapped PDO fields; used with `PusherField`           |
| `mode`            | `PusherMode` | Common mode mapping; unknown values map to `NONE`              |
| `mode_raw`        | `int`        | Raw drive mode value                                           |
| `pos`             | `int`        | Actual position, µm                                            |
| `vel`             | `int`        | Actual velocity, µm/s                                          |
| `torque`          | `int`        | Actual torque, 0.1% of rated                                   |
| `current`         | `int`        | Actual current, 0.1% of rated                                  |
| `force`           | `int`        | Force sensor value, N                                          |
| `dc_link_voltage` | `int`        | DC-link voltage, mV                                            |
| `following_error` | `int`        | Following error, µm                                            |
| `error_code`      | `int`        | Drive error code                                               |
| `alarm_bits`      | `int`        | Drive alarm bitmap                                             |
| `drive_temp`      | `List[int]`  | Drive temperature, 0.1°C, 2 channels                           |
| `motor_temp`      | `List[int]`  | Motor temperature, 0.1°C, 2 channels                           |

**`online`**: snapshots are updated asynchronously by the PDO thread, so reading
immediately after `connect()` returns may still show `online=False`. Before
using `pos` or sending commands, poll until `online=True` (see
`wait_pusher_online` in `pusher.py`).

**`target_reached`**: this directly maps DS402 status word bit 10, and this
drive does not guarantee it is set in position mode. To decide whether the
target is reached, use the encoder position, e.g.
`abs(state.pos - target) <= 250` (µm).

`has()` checks whether a PDO field is mapped:

```python
if state.has(PusherField.FORCE):
    print(state.force)
```

### 8.3 PusherMode and PusherCommand

```python
class PusherMode(IntEnum):
    NONE = 0x00
    CSP = 0x08
    CSV = 0x09

@dataclass
class PusherCommand:
    enable: bool = False
    fault_reset: bool = False
    mode: PusherMode = PusherMode.CSP
    pos: int = 0
    vel: int = 0
```

| **Mode** | `pos`                | `vel`                                                | **Description**                     |
| -------- | -------------------- | ---------------------------------------------------- | ----------------------------------- |
| `NONE`   | Not used             | Not used                                             | Disable the pusher                  |
| `CSP`    | Target position, µm  | Max speed, µm/s; 0 means the default max of 30000    | Cyclic synchronous position; interpolated by the SDK |
| `CSV`    | Not used             | Target speed, µm/s; 0 means stop                     | Cyclic synchronous velocity; smoothed by the SDK |

Notes:

- Switching modes resets the enable sequence; the pusher must be enabled again;
- `fault_reset` is a one-shot request that clears automatically after sending;
- When a travel limit is active, `pos` is clamped to the limit range.

### 8.4 pusher_count and get_pusher_status

```python
@property
def pusher_count(self) -> int: ...

def get_pusher_status(self, pusher: PusherId) -> PusherState: ...
```

`pusher_count` returns the number of connected pushers; it is `0` after the
instance is closed.

`get_pusher_status()` returns the latest PDO snapshot. Immediately after
connecting the snapshot may still hold initial values; poll until
`state.online` is `True` before using it.

### 8.5 set_pusher_command and get_pusher_command

```python
def set_pusher_command(self, pusher: PusherId, command: PusherCommand) -> None: ...
def get_pusher_command(self, pusher: PusherId) -> PusherCommand: ...
```

Sends / reads the most recent common pusher command. `get_pusher_command()`
raises `DexHandError` when there is no command or the current mode is outside
the common interface.

### 8.6 move_pusher

```python
def move_pusher(
    self,
    pusher: PusherId,
    pos_um: int,
    speed_um_per_s: int = 0,
) -> None: ...
```

Moves to an absolute position in CSP mode.

| **Parameter**    | **Type**   | **Description**                             |
| ---------------- | ---------- | ------------------------------------------- |
| `pusher`         | `PusherId` | Pusher index                                |
| `pos_um`         | `int`      | Target position, µm                         |
| `speed_um_per_s` | `int`      | Max speed, µm/s; 0 uses the default 30000   |

`speed_um_per_s` maps to the native `uint32_t` and should be non-negative;
negative values are interpreted as unsigned.

### 8.7 reset_pusher_fault

```python
def reset_pusher_fault(self, pusher: PusherId) -> None: ...
```

Requests one fault reset. The pusher is disabled during the reset and must be
enabled again afterwards.

---

## 9. Device Information and Temperature

The APIs in this section communicate with the hand boards and block briefly on
each call. Do not call them from status or error callbacks.

### 9.1 get_ctrl_firmware_version

```python
def get_ctrl_firmware_version(self, part: FingerPart) -> FirmwareVersion: ...
```

Reads the firmware version of the specified CTRL device.

### 9.2 get_ec_firmware_version

```python
def get_ec_firmware_version(self, module: HandModule) -> FirmwareVersion: ...
```

Reads the firmware version of the specified hand-board EC.

### 9.3 FirmwareVersion

```python
@dataclass
class FirmwareVersion:
    valid: bool
    major: int
    minor: int
    patch: int
```

`str(version)` returns `"major.minor.patch"`; when `valid=False` it returns
`"invalid"`.

### 9.4 get_current_temperature

```python
def get_current_temperature(self, module: HandModule) -> int: ...
```

Reads the current hand-board EC temperature in **0.01°C** (for example, `5520`
means 55.20°C).

### 9.5 get_safe_temperature and set_safe_temperature

```python
def get_safe_temperature(self, part: FingerPart) -> int: ...
def set_safe_temperature(self, part: FingerPart, celsius: int) -> None: ...
```

Reads / sets the protection temperature threshold for the specified device in
**°C**. `set_safe_temperature()` rejects values below 50.

### 9.6 read_ec_info and EcInfo

```python
def read_ec_info(self) -> List[EcInfo]: ...
```

Reads information from all EC hand boards; returns an empty list when no data
is available.

| **Field**   | **Type**       | **Description**                                        |
| ----------- | -------------- | ------------------------------------------------------ |
| `valid`     | `bool`         | Whether the information is valid                       |
| `module`    | `HandModule`   | Hand board                                             |
| `sys_id`    | `int`          | Raw SYS_ID                                             |
| `app_ver`   | `int`          | Raw application version; use `get_ec_firmware_version()` for the formatted version |
| `boot_ver`  | `int`          | Raw boot version                                       |
| `hw_ver`    | `int`          | Hardware version                                       |
| `test_time` | `int`          | Raw test timestamp                                     |
| `sn`        | `int`          | Raw EC serial number                                   |
| `serial`    | `SerialNumber` | Parsed serial number, see below                        |
| `status`    | `int`          | EC status word (bit0 admin, bit1 tactile type)         |
| `cur_temp`  | `int`          | Current temperature, 0.01°C                            |
| `admin_on`  | `bool`         | Admin mode                                             |

`SerialNumber`:

```python
@dataclass
class SerialNumber:
    valid: bool     # a valid factory SN is stored
    text: str       # DX022-S-L-M-YYYYMMDDNNNN; empty when invalid
```

For example, `DX022-S-L-M-2026BBBDAABC` means produced on 2026-11-13, batch 12,
left hand. Parsing is done by the SDK; when the serial number is not programmed
or invalid, `valid=False` and `text` is empty.

```python
for info in hand.read_ec_info():
    print(info.module.name, info.serial.text if info.serial.valid else "not programmed")
```

### 9.7 read_device_info and DeviceInfo

```python
def read_device_info(self, part: FingerPart) -> DeviceInfo: ...
```

Reads information from the specified CTRL device (not every field is always
valid).

| **Field**                       | **Type**       | **Description**                                         |
| ------------------------------- | -------------- | ------------------------------------------------------- |
| `valid`                         | `bool`         | Whether the information is valid                        |
| `sys_id`                        | `int`          | Device SYS_ID                                           |
| `app_ver`                       | `int`          | Raw integer application version; use `get_ctrl_firmware_version()` for the formatted version |
| `boot_ver`                      | `int`          | Raw boot version                                        |
| `hw_ver`                        | `int`          | Hardware version                                        |
| `test_time`                     | `int`          | Raw test timestamp                                      |
| `app_len`                       | `int`          | Application image length                                |
| `app_crc`                       | `int`          | Application image CRC                                   |
| `sn`                            | `int`          | Raw device serial number                                |
| `serial`                        | `SerialNumber` | Parsed serial number; same structure as `EcInfo.serial` |
| `status`                        | `int`          | Device status word                                      |
| `cur_temp`                      | `int`          | Current temperature, 0.01°C                             |
| `proc_temp`                     | `int`          | Protection temperature, 0.01°C                          |
| `iap_flag`                      | `int`          | IAP / boot flag                                         |
| `angle0_zero0` / `angle0_zero1` | `int`          | Ang0 zero calibration, channel 0 / 1                    |
| `angle1_zero0` / `angle1_zero1` | `int`          | Ang1 zero calibration, channel 0 / 1                    |
| `rated_cur`                     | `int`          | Rated current                                           |
| `rated_rpm`                     | `int`          | Rated speed                                             |
| `rated_temp`                    | `int`          | Rated temperature                                       |

---

## 10. Tactile

### 10.1 TactilePart

```python
class TactilePart(IntEnum):
    THUMB_TIP = 0
    THUMB_PAD = 1
    INDEX_TIP = 2
    INDEX_PAD = 3
    MIDDLE_TIP = 4
    MIDDLE_PAD = 5
    RING_TIP = 6
    RING_PAD = 7
    LITTLE_TIP = 8
    LITTLE_PAD = 9
    PALM1 = 10
    PALM2 = 11
    PALM3 = 12
    PALM4 = 13
    THUMB_FORCE = 14
    PALM_FORCE = 15
    INDEX_MIDDLE_FORCE = 16
    RING_LITTLE_FORCE = 17
    COUNT = 18
```

| **Region**                         | **Valid channels** |
| ---------------------------------- | ------------------ |
| Fingertip / pad (`*_TIP` / `*_PAD`) | 30                 |
| Palm (`PALM1`–`PALM4`)             | 24                 |
| `THUMB_FORCE`                      | 2                  |
| `PALM_FORCE`                       | 1                  |
| `INDEX_MIDDLE_FORCE`               | 4                  |
| `RING_LITTLE_FORCE`                | 4                  |

`COUNT` is only a count sentinel and must not be passed to `get_tactile()`.

### 10.2 TactileData

```python
@dataclass
class TactileData:
    values: List[int]
    count: int
```

| **Field** | **Type**    | **Description**                    |
| --------- | ----------- | ---------------------------------- |
| `values`  | `List[int]` | Channel values, length is `count`  |
| `count`   | `int`       | Valid channel count (0–30)         |

`values` contains only the valid channels and is not zero-padded.

### 10.3 get_tactile

```python
def get_tactile(self, part: TactilePart) -> Optional[TactileData]: ...
```

Returns the latest tactile data for the region; returns `None` before the first
frame is received.

Tactile frames are reported in region rotation; the SDK caches the latest frame
per region and clears the cache on reconnect.

```python
data = hand.get_tactile(TactilePart.INDEX_TIP)
if data is not None:
    print(data.count, max(data.values, default=0))
```

---

## 11. Diagnostics and Errors

### 11.1 get_diagnostics

```python
def get_diagnostics(self) -> Diagnostics: ...
```

```python
@dataclass
class Diagnostics:
    adapter_available: bool
    control_connected: bool
    maintenance_connected: bool
    pdo_healthy: bool
    expected_wkc: int
    last_wkc: int
```

| **Field**               | **Description**                                      |
| ----------------------- | ---------------------------------------------------- |
| `adapter_available`     | Adapter is open                                      |
| `control_connected`     | Control connection is established                    |
| `maintenance_connected` | Maintenance connection is established (not exposed by the Python API) |
| `pdo_healthy`           | Bus health / PDO normal flag |
| `expected_wkc`          | Expected working counter                             |
| `last_wkc`              | Raw WKC of the latest cycle (may occasionally be 0 for a single cycle during bus jitter) |

Note: `pdo_healthy` is the bus health / PDO normal flag; `last_wkc` is the raw
working counter of the latest cycle.

### 11.2 is_pdo_healthy

```python
def is_pdo_healthy(self) -> bool: ...
```

Equivalent to `get_diagnostics().pdo_healthy` (bus health / PDO normal flag).

### 11.3 error_code and error_message

```python
@property
def error_code(self) -> SysErrorCode: ...

@property
def error_message(self) -> str: ...
```

Reads the latest system-level error: when there is no error, `error_code` is
`SysErrorCode.NONE` and `error_message` is an empty string. Calling them after
the instance is closed raises `DexHandError`.

### 11.4 Exception Types

```python
class DexHandError(Exception):
    code: SysErrorCode
    message: str
```

Raised when any native API fails. `str(exc)` formats as `"CODE: message"`, or
`"CODE"` when there is no message.

```python
from dexhand import DexHandError, SysErrorCode

try:
    hand.set_control_mode(ControlMode.MIT)
except DexHandError as exc:
    if exc.code == SysErrorCode.MODE_CONFLICT:
        hand.set_control_mode(ControlMode.MIT, force=True)
```

```python
class DexHandLibraryError(RuntimeError):
    ...
```

Raised when the native library cannot be loaded, or when its ABI version does
not match the Python binding.

Passing an empty `if_name` to the `DexHandPro` constructor raises `ValueError`.

### 11.5 SysErrorCode

```python
class SysErrorCode(IntEnum):
    NONE = 0
    ADAPTER_NA = 1
    DEV_TYPE_MISMATCH = 2
    CONN_LOST = 3
    CONN_TIMEOUT = 4
    BOOT_FAILURE = 5
    PERMISSION_DENIED = 6
    DEPENDENCY_MISSING = 7
    INTERFACE_NOT_FOUND = 8
    NO_SLAVE_FOUND = 9
    PDO_LAYOUT_MISMATCH = 10
    PDO_UNHEALTHY = 11
    STATE_TRANSITION_FAILED = 12
    SDO_ABORT = 13
    SII_INVALID = 14
    UPGRADE_FAILED = 15
    MAINTENANCE_BUSY = 16
    INTERNAL = 17
    FIRMWARE_UPGRADE_REQUIRED = 18
    MODE_CONFLICT = 19
    MODE_NOT_SET = 20
```

| **Error code**              | **Description**                          |
| --------------------------- | ---------------------------------------- |
| `NONE`                      | No error                                 |
| `ADAPTER_NA`                | Adapter not available                    |
| `DEV_TYPE_MISMATCH`         | Device type mismatch                     |
| `CONN_LOST`                 | Connection lost                          |
| `CONN_TIMEOUT`              | Connection timeout                       |
| `BOOT_FAILURE`              | Boot failure                             |
| `PERMISSION_DENIED`         | Insufficient permissions                 |
| `DEPENDENCY_MISSING`        | Missing dependency                       |
| `INTERFACE_NOT_FOUND`       | Interface not found                      |
| `NO_SLAVE_FOUND`            | No slave found                           |
| `PDO_LAYOUT_MISMATCH`       | PDO layout mismatch                      |
| `PDO_UNHEALTHY`             | PDO unhealthy                            |
| `STATE_TRANSITION_FAILED`   | Slave state transition failed            |
| `SDO_ABORT`                 | SDO transaction failed                   |
| `SII_INVALID`               | Invalid SII                              |
| `UPGRADE_FAILED`            | Upgrade failed                           |
| `MAINTENANCE_BUSY`          | Maintenance connection is busy           |
| `INTERNAL`                  | Internal SDK error                       |
| `FIRMWARE_UPGRADE_REQUIRED` | Firmware too old; upgrade required       |
| `MODE_CONFLICT`             | Control mode conflict                    |
| `MODE_NOT_SET`              | Control mode not set                     |

### 11.6 FaultDomain and ConnectStage

```python
class FaultDomain(IntEnum):
    NONE = 0
    ENVIRONMENT = 1
    HARDWARE = 2
    CONFIGURATION = 3
    DEVICE = 4
    SDK = 5

class ConnectStage(IntEnum):
    IDLE = 0
    INIT = 1
    CONFIG_INIT = 2
    CONFIG_MAP = 3
    IDENTIFY = 4
    SAFE_OP = 5
    OP = 6
    VERIFY = 7
    READY = 8
```

| **FaultDomain** | **Description**                               |
| --------------- | --------------------------------------------- |
| `NONE`          | Not attributed                                |
| `ENVIRONMENT`   | Runtime environment (permissions, NIC, dependencies) |
| `HARDWARE`      | Bus / slave hardware                          |
| `CONFIGURATION` | Parameters or configuration                   |
| `DEVICE`        | Device side                                   |
| `SDK`           | Internal SDK                                  |

| **ConnectStage** | **Description** |
| ---------------- | --------------- |
| `IDLE`           | Idle            |
| `INIT`           | Adapter init    |
| `CONFIG_INIT`    | Slave configuration |
| `CONFIG_MAP`     | PDO mapping     |
| `IDENTIFY`       | Board identification |
| `SAFE_OP`        | SAFE_OP         |
| `OP`             | OPERATIONAL     |
| `VERIFY`         | Verification    |
| `READY`          | Ready           |

### 11.7 ErrorInfo

```python
@dataclass
class ErrorInfo:
    code: SysErrorCode
    domain: FaultDomain
    stage: ConnectStage
    native_code: int
    message: str
    detail: str
    remedy: str
```

| **Field**     | **Description**              |
| ------------- | ---------------------------- |
| `code`        | Error code                   |
| `domain`      | Fault domain                 |
| `stage`       | Stage where it occurred      |
| `native_code` | Native error code            |
| `message`     | Short description            |
| `detail`      | Detailed diagnostics         |
| `remedy`      | Suggested remedy             |

---

## 12. Device Operations

### 12.1 restart_device

```python
def restart_device(self, part: FingerPart) -> None: ...
```

Performs one "power off → about 100 ms → power on" restart of the specified CTRL
board (SDO command). This is the CTRL board power cycle, not motor enable;
motor enable is controlled by the `enable` field of motion commands. CTRL boot
takes about 3 seconds, so wait about 3 seconds after the restart before sending
motion commands.

### 12.2 restart_all_ctrl

```python
def restart_all_ctrl(self) -> None: ...
```

Performs one "power off → about 500 ms → power on" restart of all CTRL boards;
the same boot wait (about 3 seconds) applies.

### 12.3 request_restart_all_ec

```python
def request_restart_all_ec(self) -> None: ...
```

Requests a restart of all EC hand boards:

- The hand boards reset immediately and may not return a response;
- After calling, `disconnect()` and `connect()` again.

### 12.4 set_fill_light

```python
def set_fill_light(self, brightness: int) -> None: ...
```

Sets the fill-light brightness; it always applies to the four-finger EC board.

| **Parameter** | **Type** | **Description**                |
| ------------- | -------- | ------------------------------ |
| `brightness`  | `int`    | 0 off, 255 maximum brightness  |

This maps to a native `uint8_t`; pass a value in 0–255.

---

## 13. Types and Enum Reference

### 13.1 HandSide and HandModule

```python
class HandSide(IntEnum):
    UNKNOWN = 0
    LEFT = 1
    RIGHT = 2

class HandModule(IntEnum):
    THUMB = 0
    FOUR_FINGER = 1
    UNKNOWN = 2
```

### 13.2 FingerPart

```python
class FingerPart(IntEnum):
    THUMB_DIST = 0
    THUMB_PROX = 1
    INDEX_PROX = 2
    MIDDLE_PROX = 3
    RING_PROX = 4
    LITTLE_PROX = 5
    INDEX_MIDDLE_DISTAL = 6
    RING_LITTLE_DISTAL = 7
    COUNT = 8
```

| **Enum**              | **Description**                 |
| --------------------- | ------------------------------- |
| `THUMB_DIST`          | Thumb distal                    |
| `THUMB_PROX`          | Thumb proximal                  |
| `INDEX_PROX`          | Index proximal                  |
| `MIDDLE_PROX`         | Middle proximal                 |
| `RING_PROX`           | Ring proximal                   |
| `LITTLE_PROX`         | Little proximal                 |
| `INDEX_MIDDLE_DISTAL` | Index and middle distal         |
| `RING_LITTLE_DISTAL`  | Ring and little distal          |
| `COUNT`               | Count sentinel, not a valid device |

### 13.3 PdoVersion, ProductType and AdapterType

```python
class PdoVersion(IntEnum):
    UNKNOWN = 0
    V1_1 = 2

class ProductType(IntEnum):
    UNSUPPORTED = -1
    DX021_PRO = 0

class AdapterType(IntEnum):
    UNKNOWN = -1
    EC_SOEM = 1
```

### 13.4 PusherField

`PusherField` is used with `PusherState.has()`; each bit corresponds to one
mapped PDO field.

```python
class PusherField(IntEnum):
    STATUSWORD = 0
    MODE = 1
    POSITION = 2
    VELOCITY = 3
    TORQUE = 4
    CURRENT = 5
    FORCE = 6
    DC_LINK = 7
    FOLLOW_ERR = 8
    ERROR_CODE = 9
    ALARM_BITS = 10
    DRIVE_TEMP1 = 11
    DRIVE_TEMP2 = 12
    MOTOR_TEMP1 = 13
    MOTOR_TEMP2 = 14
```

| **Enum**      | **Description**       |
| ------------- | --------------------- |
| `STATUSWORD`  | Status word           |
| `MODE`        | Mode display          |
| `POSITION`    | Actual position       |
| `VELOCITY`    | Actual velocity       |
| `TORQUE`      | Actual torque         |
| `CURRENT`     | Actual current        |
| `FORCE`       | Force sensor value    |
| `DC_LINK`     | DC-link voltage       |
| `FOLLOW_ERR`  | Following error       |
| `ERROR_CODE`  | Error code            |
| `ALARM_BITS`  | Alarm bitmap          |
| `DRIVE_TEMP1` | Drive temperature 1   |
| `DRIVE_TEMP2` | Drive temperature 2   |
| `MOTOR_TEMP1` | Motor temperature 1   |
| `MOTOR_TEMP2` | Motor temperature 2   |

---

## 14. Safety Notes

> **This SDK controls a real robotic hand.** Incorrect use can cause personal
> injury, equipment damage or property loss. A system-level risk assessment
> must be completed before integration, and the requirements in this chapter
> must be implemented.

### 14.1 Software Emergency Stop Is Not a Safety-Rated E-Stop

- `emergency_stop()` sends zero torque over the communication link and clears
  the commands; it is a **software torque removal**, not a safety-rated
  emergency stop;
- It does not meet safety standards such as ISO 13850 and is **not latched** —
  sending an enable command again restores motion;
- It cannot act when communication is lost, a control board loses power, or the
  host application crashes;
- **It must not be used as the only safety measure.** The system must provide an
  independent physical emergency-stop button and a main power disconnect, and
  must ensure that the drive or hardware side enters a safe state when
  communication is lost.

### 14.2 Checks Before Running

- Make sure no people or obstacles are within the motion range; the hand must
  be firmly mounted, and workpieces and fixtures must not come loose;
- Make sure the supply voltage is stable and grounding is good;
- Set angle, speed, current, `kp` and `kd` within the ranges in
  [7.1](#71-jointid) and [7.2](#72-jointtarget); do not exceed the protocol
  ranges;
- On first use or after a firmware change, verify the motion direction and
  limits with small angles, low speed and low current.

### 14.3 Constraints During Operation

- Do not execute motion commands or time-consuming operations in status or
  error callbacks;
- EtherCAT does not support hot-plugging. Plugging or unplugging cables and
  powering the hand on or off must be done after disconnecting the control
  connection.

### 14.4 Electrical and Environment

- The controller and hand should be well grounded; discharge human static
  electricity (ESD) before operation;
- Avoid using the equipment in damp, dusty, flammable/explosive or strongly
  electromagnetic-interfering environments;
- Power-on order: connect the cable → power the hand → call `connect()`;
  power off in the reverse order.

### 14.5 Scope of Responsibility

- The SDK only provides control interfaces and does not include system-level
  safety design.

---

## 15. Known Limitations

1. **The Python layer does not validate parameters.** The native SDK clamps
   angles, speed and current to the ranges in [7.1](#71-jointid) and
   [7.2](#72-jointtarget) before sending; validation before the call is still
   recommended.
2. **Count enums are not valid indices.** Do not pass `JointId.COUNT`,
   `PusherId.COUNT`, `TactilePart.COUNT` or `FingerPart.COUNT` to any API.
3. **Callbacks and the GIL.** Status/error callbacks enter Python from SDK
   threads and must acquire the GIL; do not perform time-consuming work in
   callbacks, and prefer polling for high-rate use.
4. **Close order.** `disconnect()` → `close()` is recommended; the context
   manager only guarantees `close()`.
5. **Distributed as a source directory.** The release does not include a wheel;
   use it through `sys.path` / `PYTHONPATH`. See
   [2.3](#23-native-library-lookup-order) for the native library lookup rules.
6. **Behavior after close.** Status properties return safe defaults;
   `get_*` / `set_*` / `error_code` / `error_message` raise `DexHandError`.
7. **`THUMB_MIDD` spelling.** The existing spelling is kept; it means the thumb
   middle joint.
8. **Pusher in-position detection.** `target_reached` is a raw drive status bit
   that this drive does not guarantee in position mode; use the encoder
   position instead.
9. **Pusher state updates are asynchronous.** `get_pusher_status()` returns
   initial values before the first frame arrives; poll `online` before using it.

---

## 16. FAQ

### 16.1 Native Library Load Failures

Windows:

```text
[WinError 193] %1 is not a valid Win32 application
```

A 32-bit Python is loading the x64 native library. Use 64-bit Python.

```text
[WinError 126] The specified module could not be found
```

The VC++ runtime is missing. Install Microsoft Visual C++ 2015–2022 x64
Redistributable. `wpcap.dll` is delay-loaded, so a missing Npcap does not cause
this load error (but scanning returns an empty list and connect raises
`DEPENDENCY_MISSING`).

Linux:

```text
OSError: libdexhandpro.so: cannot open shared object file: No such file or directory
```

The native library path is wrong or a dependency is missing. Verify that
`libs/linux/libdexhandpro.so` exists; use `ldd libs/linux/libdexhandpro.so` to
check for missing dependencies; alternatively set the full path with
`DEXHANDPRO_LIB`.

```text
OSError: /path/to/libdexhandpro.so: cannot open shared object file
```

Same as above. If `ldd` shows `not found`, install the corresponding runtime
library (usually only the system `libstdc++`).

General:

```text
native library is missing C ABI symbols
```

The wrong native library was loaded. Verify that `DEXHANDPRO_LIB` /
`DEXHANDPRO_DLL` point to the library provided with this SDK and that it matches
the ABI version of the `dexhand` package.

```text
native SDK version ... is older than the required 1.0.4
```

The native library is older than the 1.0.4 required by this Python SDK. Use the
native library bundled with this SDK, or point `DEXHANDPRO_LIB` to a 1.0.4
library.

**Empty scanning or intermittent connection failures after a Windows update**

Windows feature updates or vendor driver updates can corrupt the Npcap
installation. Typical logs contain `STATE_TRANSITION_FAILED` or pusher
`AL=0x001E`. Reinstall Npcap (with WinPcap API-compatible mode enabled) and
restart the computer to recover. After a failed connection, power-cycle the
hand to clear latched slave errors.

### 16.2 No Adapter or Slaves Found

- Check the cable, hand power and EtherCAT topology;
- Windows: verify that Npcap is installed and run with administrator
  privileges;
- Linux: verify that you run as root or have been granted `CAP_NET_RAW`; verify
  that NetworkManager is not managing the adapter (see
  [2.1](#21-requirements));
- Run `examples/scan.py` first and check whether the adapter appears in the
  list;
- If it is still empty, check whether another program is using the adapter.

### 16.3 Pusher Issues

**`online` stays `False`**

The status snapshot is updated by the PDO thread and needs the first frame after
`connect()` returns. Poll `get_pusher_status()`; it usually becomes `True`
within a few hundred milliseconds. If it stays `False`, check whether the slave
is in OP.

**`target_reached` stays `False`**

This field directly maps DS402 status word bit 10, and this drive does not
guarantee it is set in position mode. Use the encoder position to detect
arrival:

```python
state = hand.get_pusher_status(PusherId.PUSHER0)
if abs(state.pos - target_um) <= 250:
    print("in position")
```

**Pusher does not move**

- Verify that `state.enabled` is `True`;
- Verify that `state.fault` is `False`; if not, call `reset_pusher_fault()`
  first;
- Verify that the target position is within the travel limits.

### 16.4 MODE_CONFLICT

Switching modes while joints are enabled conflicts:

```python
hand.set_control_mode(ControlMode.JOINT_POS, force=True)
```

Alternatively, call `hand.emergency_stop()` first.

### 16.5 MODE_NOT_SET

`reset_joints()` and commands that enable joints require a non-zero-torque
mode:

```python
hand.set_control_mode(ControlMode.JOINT_POS)
```

### 16.6 PDO Unhealthy / Slave Dropped to SAFE_OP

- Check `expected_wkc` and `last_wkc` in `get_diagnostics()`;
- Verify that nothing blocks the bus for a long time within a PDO cycle;
- On Windows, check Npcap and administrator privileges; on Linux, check root /
  `CAP_NET_RAW` and whether another program is using the adapter;
- Check the cable connection;
- Disconnect and `connect()` again.

### 16.7 Status Callback Not Firing

- Verify that `set_status_callback(callback)` has been called;
- Verify `connect(listen=True)`, or `listen(True)` /
  `set_realtime_response(rate, True)`;
- Verify that `listening` is `True`;
- The callback rate is controlled by `set_realtime_response()`.

---

## 17. Units

| **Data**                                                     | **Unit**                 |
| ------------------------------------------------------------ | ------------------------ |
| Joint angle (`JointState.angle`)                             | 0.01°                    |
| Joint target angle (`JointTarget.target_deg`)                | degrees                  |
| Motor speed                                                  | rpm                      |
| Motor current                                                | mA                       |
| Joint gains `kp` / `kd`                                      | raw integer values       |
| EC / device temperature                                      | 0.01°C                   |
| Protection temperature (`get_safe_temperature` / `set_safe_temperature`) | °C         |
| Pusher position                                              | µm                       |
| Pusher velocity                                              | µm/s                     |
| Pusher torque / current                                      | 0.1% of rated            |
| Pusher force                                                 | N                        |
| Pusher temperature                                           | 0.1°C                    |
| Tactile channel value                                        | raw sensor value         |
| `receive_timestamp`                                          | steady_clock microseconds |

---

## 18. Document Revision History

| **Date**   | **Version** | **Description**                                                                                                                                                                                                                        |
| ---------- | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 2026-12-09 | 1.0.2       | Matches native SDK 1.0.4 (C ABI 2); validates the minimum native SDK version 1.0.4 at load; `pdo_healthy` is the bus health / PDO normal flag; angles, speed and current are clamped by the native layer. |
| 2026-12-08 | 1.0.1       | Matches native SDK 1.0.3 (C ABI 2); validates the minimum native SDK version at load; synchronized version information, MIT signed speed/current ranges, and Npcap delay-load and reinstall notes. |
| 2026-11-19 | 1.0.0       | Added Linux (Ubuntu 22.04/24.04 x86_64) support notes; added the safety chapter; removed the deleted `set_ctrl_enable`; corrected CTRL restart semantics; unified the "native library" wording; renamed the release native-library directory to `libs/`. |
| 2026-11-13 | 1.0.0       | Full interface proofread: fixed version API names, package layout, example list and `get_hand_info` cache notes; added joint angle/speed/current ranges per protocol; added `move_joint` coupling rules, the shared `listen` / `set_realtime_response` switch, serial number parsing, and pusher `online` / `target_reached` notes. |
| 2026-11-12 | 1.0.0       | Initial Python user interface documentation.                                                                                                                                                                                        |
