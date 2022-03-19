# Conventions

**Indentation and whitespace:**

- Indent using (4) spaces (never tabs!).

**Naming conventions:**

- Match ThreadX / STM32 naming conventions (most of the time) for consistency.
- Variables named in `snake_case`.
- Pointers end with `_ptr`.
- Functions named in `snake_case`.
- Struct typedefs end with `_t`.
- Functions which operate on structs prefixed with the name of the struct. For example: `foo_create(foo_t* foo_ptr)`.
- Macros and defines in `ALL_CAPS`.

**Formatting:**
- Similarly to naming, we match the conventions of ThreadX and STM32 for consistency.
- Braces go on new lines.

  ✅ Yes:
  ```C
  if (condition)
  {
      // ...
  }
  ```

  ❌ No
  ```C
  if (condition) {
      // ...
  }
  ```

- Spaces between keywords such as `while`, `for` and `if` and conditions:

    ✅ Yes:
  ```C
  while (condition)
  {
      // ...
  }
  ```

  ❌ No
  ```C
  while(condition)
  {
      // ...
  }
  ```

**Documentation:**

- Include the file header below in every file. 
   ```C
   /***************************************************************************
    * @file   my_file.c
    * @author An Author (aa1g18@soton.ac.uk)
    * @date   2021-11-30
    * @brief  Brief description of the file / module 
    ***************************************************************************/
   ```
- Use Doxygen comment tags for functions.
  ```C
  /**
   * @brief       A brief description of the function
   *
   * @details     If relevant, extended details about the implementation of the
   *              function and its usage.
   *
   * @param[in]   x      A description of an input parameter
   * @param[out]  f      A description of an output parameter
   *
   * @return      A description of the return value
   */
  int my_function(int x, int f)
  {
      // ...
  }
  ```
- Put the documentation in the source files and not the headers (this encourages updating comments when the implementation changes).





# Embedded C Basics

**Header and source files:** 
- Put include guards in headers.
- Try to only put what is absolutely essential for the interface of a module in the header files. Imagine that functions with prototypes in the header are analogous to `public` functions in a C++/Java/etc class and functions with prototypes in the source file are `private`.
- Only `#include` other headers inside a header if it will be required for the interface. If the header is only required for internal implementation, just include it in the source file.
- If functions are only required for the internal implementation of a module, put them only in the source file and declare them as `static`.
- Don't declare instances of global variables in headers, prefer to extern them and create them in the source file.

**Macros:**
- Restrict the scope of macros as much as possible.
- Don't abuse the pre-processor!

**Dynamic memory allocation:**
- Never use `malloc()` / `calloc()` / `free()`. Use of these functions is widely discouraged on embedded systems, especially in safety-critical applications. 
- Instead, prefer to use fixed sized buffers which have a known size at compile time.
- If you really need dynamic memory allocation, you can create a fixed size memory pool in ThreadX and use `tx_byte_allocate()` and related functions to allocate / free memory from that pool.

**Structs:**




# Workspace

**STM32CubeIDE workspace:**
- The IDE generates the folder `Core` which has a bunch of auto-generated config code in it. Generally we don't want to touch anything in there.
- Convention is to have a folder named after your organization (we have the `SUFST` folder).
- `SUFST/Inc` for header files.
- `SUFST/Src` for source files.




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


