# Basics

Indentation and whitespace:

- Indent using (4) spaces (never tabs!).

Naming conventions:

- Match ThreadX / STM32 naming conventions (most of the time) for consistency.
- Variables named in `snake_case`.
- Pointers end with `_ptr`.
- Functions named in `snake_case`.
- Functions which operate on structs prefixed with the name of the struct. For example: `foo_create(foo_t* foo_ptr)`.
- Struct typedefs end with `_t`.
- Macros and defines in `ALL_CAPS`.

Documentation:

- Use Doxygen comment tags.
- Put the documentation in the source files and not the headers (this encourages updating comments when the implementation changes).

C basics:
 
- Put include guards in headers
- Don't declare instances of global variables in headers, prefer to extern them and create them in the source file.


# Files and Workspace

STM32CubeIDE workspace:

- The IDE generates the folder `Core` which has a bunch of auto-generated config code in it. Generally we don't want to touch anything in there.
- Convention is to have a folder named after your organization (we have the `SUFST` folder).
- `SUFST/Inc` for header files.
- `SUFST/Src` for source files.

C headers / source files:

- Try to only put what is absolutely essential for the interface in the header files (this speeds up compilation in large projects).
- Only `#include` headers inside a header if it will be required for the interface. If the header is only required for internal implementation, just include it in the source file.
- If functions are only required for the internal implementation of a module, put them only in the source file and declare them as `static`.



# Structs / Context Types





# Dynamic Memory Allocation

- Never use `malloc()` / `calloc()` / `free()`. Use of these functions is widely discouraged on embedded systems, especially in safety-critical applications. 
- Instead, prefer to use fixed sized buffers which have a known size at compile time.
- If you really need dynamic memory allocation, you can create a fixed size memory pool in ThreadX and use `tx_byte_allocate()` and related functions to allocate / free memory from that pool.



# Misc

- Don't put an `else` after an `if` statement containing a `return`.

  ✅ Yes:

  ```C
  if (result == 2)
  {
      return;
  }
  
  // do other stuff...
  ```

  ❌ No:

  ```C
  if (result == 2)
  {
      return;
  }
  else
  {
     // do other stuff...
  }
  ```

- Avoid increment / decrement operators inside an assignment / comparison.

  ✅ Yes:

  ```C
  int x = i;
  i++;
  ```

  ❌ No:

  ``````c
  int x = i++;
  ``````

  
