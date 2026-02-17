# server_web_interfaces

ROS 2 **interface package** that defines the service and action used by the Web UI
bridge to receive UI commands as a JSON payload.

This package contains **no runtime nodes**. You build/install it so other packages
can import the generated interfaces and use them at runtime.

---

## Contents

- [What is in this package](#what-is-in-this-package)
- [Interfaces](#interfaces)
  - [`UiCommand.srv`](#uicommandsrv)
  - [`UiCommand.action`](#uicommandaction)
- [Dependencies](#dependencies)
- [Build](#build)
- [How it is used](#how-it-is-used)
  - [Service example](#service-example)
  - [Action example](#action-example)
- [Troubleshooting](#troubleshooting)
- [License](#license)

---

## What is in this package

`server_web_interfaces` provides a stable contract between:
- a **Web UI ROS bridge** (server side), and
- clients such as **BT adapters / stubs** (client side).

In this workspace, typical users are:
- `nao_server_web` (provides `/robot/ui/command` service)
- `nao_hri_demo_nodes/ui_stub` (calls the service and reports `/hri/ui_result`)

---

## Interfaces

### `UiCommand.srv`

File: `srv/UiCommand.srv`

Request:
- `string json`  (JSON command payload)

Response:
- `bool success`
- `string message`

Typical usage: fire-and-forget command submission where the caller only needs an
immediate ACK/NACK.

---

### `UiCommand.action`

File: `action/UiCommand.action`

Goal:
- `string json`  (JSON command payload)

Result:
- `bool success`
- `string message`

Feedback:
- `float32 seconds_remaining`

Typical usage: commands with a **duration** where the client wants progress
feedback (e.g., remaining time) and a final result.

---

## Dependencies

This is a pure interface package. It relies on standard ROS 2 interface
generation (e.g., `rosidl_default_generators` / `rosidl_default_runtime`).

No third-party Python modules are required.

---

## Build

From the workspace root:

```bash
source /opt/ros/rolling/setup.bash
colcon build --packages-select server_web_interfaces
source install/setup.bash
```

To build everything (including dependents), just run `colcon build`.

---

## How it is used

### Service example

1) Verify the type:

```bash
ros2 interface show server_web_interfaces/srv/UiCommand
```

2) Call the service with a JSON string:

```bash
ros2 service call /robot/ui/command server_web_interfaces/srv/UiCommand \
"{json: '{\"mode\":\"speak\",\"text\":\"Hello\",\"duration\":2.0}'}"
```

Notes:
- The JSON schema is defined by the **server implementation**, not by this
  package. This package only transports an opaque `string json`.

---

### Action example

1) Verify the type:

```bash
ros2 interface show server_web_interfaces/action/UiCommand
```

2) Send an action goal:

```bash
ros2 action send_goal /robot/ui/command_action server_web_interfaces/action/UiCommand \
"{json: '{\"mode\":\"video\",\"video\":\"demo.mp4\",\"duration\":5.0}'}" \
--feedback
```

---

## Troubleshooting

- **`ros2 interface show ...` fails**
  - Ensure you built the workspace and sourced `install/setup.bash`.

- **Service/action exists but calls fail**
  - Confirm the server is running and the endpoint names match:
    - service: `/robot/ui/command`
    - action: `/robot/ui/command_action`
  - Check server logs for JSON validation errors.

---

## License

See the repository-level `LICENSE` file.# server_web_interfaces