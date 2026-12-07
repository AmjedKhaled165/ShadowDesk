# ShadowDesk

Ultra-lightweight Windows desktop privacy utility for real-time window cloaking during screen sharing and recording sessions (Zoom, Microsoft Teams, Discord, Google Meet, OBS).

Developed by Amjed Khaled.

## Features

- **Exclude From Capture**: Target applications remain fully interactive on your primary display while being excluded from desktop capture APIs (`WDA_EXCLUDEFROMCAPTURE`). Remote participants see desktop wallpaper instead of private application windows.
- **Stealth Mode**: ShadowDesk automatically masks its own controller process from capture buffers and previews.
- **Taskbar & Alt+Tab Cloaking**: Strips target windows from the Windows shell taskbar and Alt+Tab cycling switcher via extended window styles (`WS_EX_TOOLWINDOW`).
- **Global Hotkey Interceptors**:
  - `F8` (or `Ctrl + Shift + H`): Instantly toggle visibility and minimization states for protected windows.
  - `F7`: Toggle the ShadowDesk control interface.
- **Real-time Pipeline Preview**: Desktop mirror validating capture feed exclusion before going live on meetings.

## Technical Architecture

- **Language**: Rust
- **Platform**: Windows 10 (x86 or x64) and Windows 11 (x64)
- **Subsystem**: Win32 / Desktop Window Manager (DWM)
- **Key APIs**:
  - `SetWindowDisplayAffinity`
  - `RegisterHotKey` / Global Low-Level Hooks
  - `GetWindowLongPtr` / `SetWindowLongPtr`

## Quick Start

### Run a release build

Download the installer or ZIP from [GitHub Releases](https://github.com/AmjedKhaled165/ShadowDesk/releases).

- On 64-bit x86 Windows, run `ShadowDeskInstaller.exe`, or extract `ShadowDesk.zip` and start `ShadowDesk64.exe`.
- On 32-bit x86 Windows, extract `ShadowDesk.zip` and start `ShadowDesk32.exe`. The installer requires an x64-compatible system.

Open PowerShell in the extracted folder to see the command-line options. For the 64-bit ZIP build, run the following command.

```powershell
.\ShadowDesk64.exe --help
```

### Hotkey Reference

| Shortcut | Action |
| --- | --- |
| `F8` or `Ctrl + Shift + H` | Toggle Show / Minimize protected windows |
| `F7` | Toggle ShadowDesk control window |

### Build from source

Install [Rust via rustup](https://rustup.rs/) and [Visual Studio Build Tools](https://learn.microsoft.com/cpp/build/vscpp-step-0-installation) with the **Desktop development with C++** workload, including the MSVC toolset and Windows SDK. The repository's [`rust-toolchain.toml`](rust-toolchain.toml) selects Rust nightly when you run Cargo from the checkout.

```powershell
git clone https://github.com/AmjedKhaled165/ShadowDesk.git
Set-Location ShadowDesk
rustup target add x86_64-pc-windows-msvc
cargo build --locked --release --target x86_64-pc-windows-msvc
```

The executable is `target\x86_64-pc-windows-msvc\release\ShadowDesk.exe`. For a 32-bit build, use `i686-pc-windows-msvc` in both commands and in the output path.

### Report a problem

If the installer or build fails, [open an issue](https://github.com/AmjedKhaled165/ShadowDesk/issues/new) with your Windows version and architecture, the release or commit you tried, and the first error message. For a source build, include the output of `rustup show active-toolchain`.

## License
MIT License.
