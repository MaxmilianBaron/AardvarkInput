# AardvarkInput

C++17 Windows controller input for Xbox-compatible XInput controllers and
DualSense devices via DirectInput. Provides a shared button and axis state,
radial deadzone normalization, device selection, and reconnect handling.
Applications own their key bindings, focus rules, and gameplay actions.

Add this directory with CMake `add_subdirectory`, or install it and use
`find_package(AardvarkInput CONFIG REQUIRED)`. Link `AardvarkInput::Input` and
include `<aardvark_input/windows_devices.h>`. Poll
`WindowsDevices::read(HWND, milliseconds)` using a monotonic clock. Forward
`WM_DEVICECHANGE` to
`ControllerDeviceNotifications::Observe` when using window notifications.
The state and normalization header also builds independently of Win32.

```cpp
#include <aardvark_input/windows_devices.h>

aardvark::input::WindowsDevices controllers;
// In the input loop, with an application window and a monotonic timestamp:
auto sample = controllers.read(window, now_ms);
auto left = aardvark::input::Normalize(sample.pad.lx, sample.pad.ly, 20);
```

On Windows, enable `AARDVARK_INPUT_TESTS` to check polling with an injected
XInput provider:

```sh
cmake -S . -B build -DAARDVARK_INPUT_TESTS=ON
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
cmake --install build --config Release --prefix install
```

[MIT license](LICENSE)
