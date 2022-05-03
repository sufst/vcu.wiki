# STM32CubeIDE
STM32CubeIDE is available on most platforms [here](https://www.st.com/en/development-tools/stm32cubeide.html).

# Command Line (`stlink` + `arm-none-eabi`)
## macOS
Install [Homebrew](https://brew.sh/):
```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
Install `stlink`, `gcc-arm-embedded` and `open-ocd` via Homebrew:
```sh
brew update
brew install stlink
brew install gcc-arm-embedded
brew install open-ocd
```
Install STM32CubeMX configuration editor, available [here](https://www.st.com/en/development-tools/stm32cubemx.html).

## Linux (?)