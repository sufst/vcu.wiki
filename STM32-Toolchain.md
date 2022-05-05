# STM32CubeIDE
STM32CubeIDE is available on most platforms [here](https://www.st.com/en/development-tools/stm32cubeide.html).

# VS Code
## macOS
Install [Homebrew](https://brew.sh/) (if not already installed):
```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
Install `stlink` (ST command line tools) and (optionally) `open-ocd` (open on-chip debugger) via Homebrew:
```sh
brew update
brew install stlink
brew install open-ocd
```
Install the `arm-none-eabi` toolchain (embedded ARM compiler + tools), available [here](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads). By default it installs to `/Applications/ARM/bin`, add this to your path in `~/.zshrc` or `~/.bashrc`:
```sh
export PATH="/Applications/ARM/bin:$PATH"
```

Download the installer for the STM32CubeMX MCU configuration editor, available [here](https://www.st.com/en/development-tools/stm32cubemx.html). Run the installer, which will probably immediately crash. To fix this run the following command to clear all file attributes `-c` for every file in the app package recursively `-r` (replacing `<version>` with the latest version of the app):
```
sudo xattr -cr ~/Downloads/en.stm32cubemx-mac_v<version>/SetupSTM32CubeMX-<version>.app/
```
⚠️ If you launch this app the normal way by opening `STM32CubeMX.app`, code generation will not work. Instead, launch the executable directly from the command line:
```sh
/Applications/STMicroelectronics/STM32CubeMX.app/Contents/MacOs/STM32CubeMX
```
To save time, add it as an alias or to your path:
```sh
alias cubemx="/Applications/STMicroelectronics/STM32CubeMX.app/Contents/MacOs/STM32CubeMX"
```

## Linux (?)


## Windows
Download the installer for the STM32CubeMX MCU configuration editor, available [here](https://www.st.com/en/development-tools/stm32cubemx.html). Run the installer.

Install the `arm-none-eabi` toolchain (embedded ARM compiler + tools), available [here](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads).

Install `stlink` (ST command line tools), available [here](https://github.com/stlink-org/stlink/releases/tag/v1.7.0).

Make sure `arm-none-eabi` and `stlink` tools are on your path.
Make sure `STM32CubeMX.exe` is on your path.
Make sure VS Code is able to open a Git Bash terminal (not powershell).

