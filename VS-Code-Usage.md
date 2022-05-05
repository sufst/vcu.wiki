# Build Tasks
| Label    | Description                         | Dependencies            |
|----------|-------------------------------------|-------------------------|
| build    | Build using make and ARM toolchain  | `make`, `arm-none-eabi` |
| clean    | Clean build directory               | `make`                  |
| flash    | Flash binary to MCU                 | `st-flash`              |

# Debugging
| Label           | Dependencies |
|-----------------|--------------|
| debug (stutil)  | `st-util`    |
| debug (openocd) | `openocd`    |

# Code Generation
- Use STM32CubeMX for code generation and peripheral configuration
- Run `code_gen.py` (generate code task) after changing peripheral configuration