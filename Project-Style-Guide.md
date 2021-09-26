# Project Style Guide

For this project, we are going to try to adhere to the [PEP 8 Style Guide for Python Code](https://www.python.org/dev/peps/pep-0008/). While the entire style guide is available at the link in the previous sentence, a few important conventions are listed below for ease of access.

# Imports
* Imports should usually be on separate lines.
* Imports are **always** put at the top of the file, just after any module comments and docstrings, and before module globals and constants.
* Wildcard imports (`from <module> import *`) should be avoided, as they make it unclear which names are present in the namespace, confusing both readers and many automated tools.

# Comments
* Comments that contradict the code are worse than no comments. Always make a priority of keeping the comments up-to-date when the code changes!
* Comments should be complete sentences. The first word should be capitalized, unless it is an identifier that begins with a lower case letter (never alter the case of identifiers!).
* Documentation Strings (a.k.a. "docstrings")
  * Docstring conventions are immortalized in [PEP 257](https://www.python.org/dev/peps/pep-0257).
  * Docstrings should appear after the def line of modules, classes, methods, and functions.
  * There is no blank line either before or after the docstring.
  * The docstring is a phrase ending in a period. It prescribes the function or method's effect as a command ("Do this", "Return that"), not as a description; e.g. don't write "Returns the pathname ...".
  * Docstrings start and end with """. The """ that ends a multiline docstring should be on a line by itself. For example:
  ```
    def get_number_list(number, remove_decimal=True):
    """Return a list made out of the digits in the given number.

    Parameters
	----------
	number (int or float): the number to be converted into a list
	remove_decimal (boolean): False if decimals should be included in the resulting list
    """
  ```
  * For one liner docstrings, please keep the closing """ on the same line.
  ```
    """Return the answer."""
  ```

# Naming Conventions
* Modules (i.e., a single Python file) should have short, all-lowercase names. Underscores can be used in the module name if it improves readability.
* Packages (i.e., a collection of Python modules) should also have short, all-lowercase names, although the use of underscores is discouraged.
* Class names should normally use the CapWords convention.
* Function names, variable names, method names, and instance variables should be lowercase, with words separated by underscores as necessary to improve readability.
  * Use one leading underscore only for non-public methods and instance variables.
* Constants are usually defined on a module level and written in all capital letters with underscores separating words. Examples include MAX_OVERFLOW and TOTAL.
* Avoid using the same variable name for different things.
```
  Yes:
    count = 1
    message = 'a string'
    def func():
      pass  # Do something

  No:
    a = 1
    a = 'a string'
    def a():
      pass  # Do something
```
* Use descriptive variable names (see example immediately above).
* Never use the characters 'l' (lowercase letter el), 'O' (uppercase letter oh), or 'I' (uppercase letter eye) as single character variable names. In some fonts, these characters are indistinguishable from the numerals one and zero. When tempted to use 'l', use 'L' instead.

# Whitespace
* Always surround the following binary operators with a single space on either side: assignment (=), augmented assignment (+=, -= etc.), comparisons (==, <, >, !=, <>, <=, >=, in, not in, is, is not), Booleans (and, or, not).

```
  Yes: i = i+1

  No: i=i+1
```
* Don't use spaces around the = sign when used to indicate a keyword argument or when used to indicate a default value for an unannotated function parameter.

```
  Yes:
    def complex(real, imag=0.0):
      return magic(r=real, i=imag)

  No:
    def complex(real, imag = 0.0):
      return magic(r = real, i = imag)
```
