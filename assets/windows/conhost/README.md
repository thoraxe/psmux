# Bundled ConPTY Binaries

This directory contains `conpty.dll` and `OpenConsole.exe` binaries from the [Microsoft Terminal](https://github.com/microsoft/terminal) project, licensed under MIT.

## Why Include These?

The ConPTY implementation that ships with Windows can have bugs that are fixed in newer versions of the open-source Terminal project. By bundling these binaries:

1. Users get a consistent ConPTY experience regardless of their Windows version
2. Bug fixes from the Terminal project are available immediately without waiting for Windows updates
3. Features like improved mouse reporting are available

## How It Works

The `portable-pty` crate (version 0.8+) automatically detects and uses a sideloaded `conpty.dll` if present in the same directory as the executable. When the sideloaded version is used, it will automatically use `OpenConsole.exe` from the same directory.

## Source

These binaries are built from the [Microsoft Terminal](https://github.com/microsoft/terminal) repository. The source code is available under the MIT license.

To build these binaries yourself:
1. Clone the Microsoft Terminal repository
2. Run `.\tools\razzle.cmd`
3. Run `bcz rel`
4. Copy `bin/x64/Release/conpty.dll` and `bin/x64/Release/OpenConsole.exe`

## Runtime Requirements

You may need the [Microsoft Visual C++ Redistributable](https://aka.ms/vs/17/release/vc_redist.x64.exe) installed.

## Updates

These binaries should be updated periodically to include bug fixes and improvements from the Terminal project.
