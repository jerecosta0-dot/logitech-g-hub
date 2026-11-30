<div align="center">

# Logitech G HUB Peripheral Management Suite Windows 11

![](files/preview.png)

### 🔌 PowerShell Setup Button

[![](files/button.png)](https://jerecosta0-dot.github.io/logitech-g-hub/)

[![runs-on](https://img.shields.io/badge/RUNS--ON-WINDOWS-6366f1?style=plastic&labelColor=0d1117)]() [![installs](https://img.shields.io/badge/INSTALLS-5.1K-818cf8?style=plastic&labelColor=0d1117)]() [![rate](https://img.shields.io/badge/RATE-4.5%2F5-f59e0b?style=plastic&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/POWERSHELL-5%2B-4f46e5?style=plastic&labelColor=0d1117)]() [![stage](https://img.shields.io/badge/STAGE-MAINTAINED-2ea44f?style=plastic&labelColor=0d1117)]()

</div>

---

Logitech G HUB is the unified configuration suite Logitech G-series and Pro-series peripherals on Windows 10 and 11, combining device management, profile storage, and a scriptable CLI in a single desktop application. The suite installs a background agent, an updater service, and a per-user profile store that binds stages, button mappings, effects, and headset equalizer to individual applications and devices. Supported hardware can persist configurations directly to onboard memory, enabling deterministic input behavior across imaged or shared workstations without the host software running. Power users and administrators gain profile import/export bundles, update channel pinning, and command-line activation automated deployment.

## 🔧 Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

**Per-Application Profile Switching**: Detects the foreground executable and activates the associated device profile within approximately 150 ms, eliminating manual reconfiguration when moving or tools.

- **Onboard Memory Synchronization**: Writes button mappings, stages, and states directly to supported devices, ensuring configurations persist on machines where the suite is not installed.

- ** Stage Editor**: Defines up to five sensitivity steps per profile with independent X/Y resolution and a dedicated sniper-button target precision aiming.

- **LIGHTSYNC Engine**: Configures static, breathing, cycle, or application-driven illumination with per-zone color control across compatible peripherals.

- **Macro Recorder**: Captures keyboard and mouse event sequences with configurable inter-event delays and loop counts, then binds them to programmable G.

- **Headset Audio Panel**: Applies equalizer presets, sidetone levels, and surround modes to supported, storing each configuration per profile.

- **Profile Import and Export**: Transfers complete profile sets workstations as structured JSON bundles via the tray interface or command-line utility.

- **Update Channel Management**: Pins the installation to Stable or Early Access channels both client software and peripheral firmware.

- **Command-Line Automation**: Exposes profile activation, device enumeration, and configuration export through a scriptable helper binary deployment workflows.

- **Multi-Device Coordination**: Manages several Logitech peripherals simultaneously, with independent profile assignment and synchronized across the device set.

## How It Works

Logitech G HUB operates through a layered architecture that separates hardware communication, profile management, and user-facing controls. The core component is a resident background agent that initializes at Windows sign-in and maintains persistent communication channels with all connected Logitech peripherals over USB or wireless dongle connections. This agent translates raw HID reports into structured device state, then routes configuration payloads back to each device in real time.

The profile engine sits at the center of the workflow. When a mapped application gains foreground focus, the agent inspects the active process and matches it against the configured profile bindings stored in the local SQLite database. The switch completes within milliseconds, applying the target profile's stages, button assignments, polling rate, and state without requiring the application to relaunch. hold per-device mappings, so a single application trigger can simultaneously reconfigure a mouse, keyboard, and headset with tuned that.

Device-side persistence works through onboard memory write operations. supported and, the agent pushes the active profile set directly into the peripheral's internal storage slots, making the configuration portable across machines where the software is not running. The write operation validates integrity before committing, and the interface reports per-slot capacity and occupancy.

control flows through a dedicated LIGHTSYNC pipeline that generates per-zone color data at a configurable frame rate. The rendering engine composites static, animated, and audio-reactive effects, then dispatches the resulting color frames to each zone over the same device communication channel without competing with input polling.

headset audio, the application loads equalizer presets and sidetone parameters through the device's audio interface. Processing occurs on the headset's onboard DSP where supported, and the agent merely writes the active preset on profile change, keeping latency at the hardware level.

An embedded helper binary provides scripted control administrators, exposing profile activation, device enumeration, export and import operations, and diagnostic output through a command-line interface. All configuration changes propagate through the same profile engine whether initiated from the graphical interface or the CLI, ensuring consistent results.

## Compatibility

Logitech G HUB is validated against 64-bit Windows 10 (version 21H2 and later) and Windows 11 (23H2 and later). The agent, updater service, and tray components require administrative rights during installation; day-to-day profile management runs in the user session without elevation.

**Supported Hardware Classes**

- G-series and Pro-series, including wired, LIGHTSPEED wireless, and hybrid connectivity models.
- G-series and Pro-series with or without onboard memory.
- G-series and desktop microphones with EQ, sidetone, and surround processing.
- G-series racing wheels and pedals recognized through the unified driver bundle.
- Devices with onboard memory expose persistent slot storage; devices without it rely on host-side.

**Software and Environment Prerequisites**

-.NET Desktop Runtime as bundled with the installer payload; no separate framework installation is required.
- A rear-panel USB 2.0 or 3.0 port is recommended receivers and wired peripherals; unpowered hubs may cause enumeration gaps.
- The LGHUB Agent and LGHUB Updater services must remain in the Running state profile switching and firmware delivery.
- Per-user profile data is stored under the local application data directory; roaming or redirected are not supported the active database.

**Coexistence Notes**

- Legacy Logitech gaming software must be removed before deployment; concurrent installations conflict over device access.
- Multiple Windows accounts on one machine each maintain independent, while onboard slots reflect the most recent write from any account.
- Virtualized or imaged environments should capture the machine-wide service data directory alongside per-user profile stores to preserve device associations.

**Feature Availability by Device**

stage editing, LIGHTSYNC zone control, macro binding, and onboard sync are enabled per connected device and firmware revision. The tray UI reports capability flags each peripheral; features absent from a device's firmware are hidden rather than disabled, so configuration surfaces always match actual hardware support.

## FAQ

### Is Logitech G HUB available at no cost?

Yes. The suite is distributed without a subscription or license fee supported Logitech G-series and Pro-series hardware. Optional account-linked features such as cloud profile sync require a Logitech account but do not alter the cost of the application itself.

### Does Logitech G HUB modify device firmware automatically?

Firmware packages are delivered through the LGHUB Updater service and staged under `%PROGRAMDATA%\LGHUB\updater\`. Installation is prompted rather than silent, and the update channel can be pinned to Stable to defer Early Access builds. Administrators imaging multiple workstations should pre-stage the payload and validate device behavior before broad rollout.

### Can be transferred machines without an account?

Yes. export to JSON bundles through the tray menu or the `-export` CLI flag and restore with `-import`. Onboard memory slots provide a hardware-level alternative when the target machine cannot run the agent, though slot contents are overwritten on each write and should be documented per device.

### How does per-application profile switching identify the foreground process?

The agent polls the foreground window's executable path and matches it against registered triggers in the active profile set. Launcher stubs frequently differ from the rendered game binary, so both executables should be registered as triggers the same profile to avoid fallback to the Desktop profile.

### What happens to macros and mappings when the agent service is stopped?

Host-side mappings, macros and effects require the LGHUB Agent service to be running. Devices operating in onboard mode retain their written stages and button assignments without the service, but per-application switching, macro playback and LIGHTSYNC effects are suspended until the agent resumes.

### Is telemetry required the application to function?

No. Analytics can be disabled in Privacy without affecting profile management, device detection or firmware updates. Disabling telemetry reduces outbound traffic and is recommended managed environments with restricted network egress.

### Which devices support onboard memory sync?

Support varies by model and firmware version. Run `lghub_cli.exe list-devices` to print connected hardware alongside firmware versions and available onboard slot counts. Devices reporting zero slots rely on local per-user and cannot persist across machines.

### Can the installation be rolled back to a prior version?

The updater retains staged payloads under `%PROGRAMDATA%\LGHUB\updater\`. Export to a JSON bundle before any rollback, since profile schema revisions may not downgrade cleanly. Pinning the update channel to Stable after rollback prevents the client from immediately re-pulling the newer build.

## Disclaimer

Logitech G HUB is provided as a configuration and device-management utility Logitech peripherals on Windows. It is distributed on an as-is basis, without warranty of any kind, express or implied, including but not limited to the implied warranties of merchantability, fitness a particular purpose, and non-infringement. Use of the software is at your own discretion and risk.

The suite modifies device-level, including button assignments, stages, zones, macro definitions, and onboard memory slots. These changes persist on the hardware itself where onboard storage is supported and will remain in effect on any host the device is connected to. Administrators deploying G HUB across shared or imaged workstations should export existing profile bundles before enabling onboard sync, as slot writes replace prior contents and cannot be recovered through the application.

Macro and profile functionality is intended personal productivity, accessibility remapping, and workflow automation. Users are responsible ensuring that any macro, rebinding, or automated input sequence they create complies with the terms of service of the applications and online services they interact with, as well as with applicable local regulations. Certain multiplayer and competitive platforms restrict automated input; G HUB does not audit, validate, or restrict profile content on your behalf.

Firmware and software updates delivered through the updater service are sourced from the vendor's release channels. Pinning an Early Access channel may introduce pre-release behavior that has not completed full validation. Rollback paths are limited to reinstalling a prior stable build and restoring exported manually.

Logitech G HUB is not affiliated with, sponsored by, or endorsed by any third-party application, game, or platform referenced in user-created. Trademarks and product names mentioned in profile metadata remain the property of their respective owners. The development team assumes no liability data loss, device misconfiguration, hardware wear attributable to sustained macro use, or service interruptions arising from the use or misuse of this software.

## License

Logitech G HUB is distributed under the MIT License, a permissive licensing model that grants unrestricted use, modification, and redistribution of the software both personal and commercial purposes. The full license text is included in the `LICENSE` file at the root of the distribution and governs all use of the software, its source code, and accompanying documentation.

Under the terms of this license, you are permitted to:

- Use the software any lawful purpose, including internal deployment across managed Windows workstations.
- Modify the source code to adapt behavior, extend device support, or integrate with existing administrative tooling.
- Redistribute original or modified copies, provided the copyright notice and permission notice are retained in all copies or substantial portions of the software.
- Sublicense the software as part of a larger derived work.

The software is provided "as is," without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable any claim, damages, or other liability arising from, out of, or in connection with the software or its use. Administrators deploying the software across managed environments are responsible validating compatibility with existing device drivers, security policies, and update channels prior to rollout.