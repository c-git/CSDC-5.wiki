# This is meant to be a quick reference for coding style and formatting for the project

## C
We will for the most part be following [SEL-94-003](http://mechatronics.me.wisc.edu/labresources/DataSheets/NASA-GSFC_C_Programming_Styles-94-003.pdf) C Style Guide. See some excerpts below.

### Naming Convention
2.4.3 Capitalization
- Variables:  Use lower-case words separated by underscores.
- Function names:  Capitalize the first letter of each word; do not use underscores.
- Constants:  Use upper-case words separated by underscores.
- C bindings:  Use the letter “c” followed by an underscore and the binding name.


***

## Python
We will be following [PEP 8 -- Style Guide for Python Code](https://www.python.org/dev/peps/pep-0008/). See excerpts below.

### Naming Convention
- Variables:  Use lower-case words separated by underscores.
- Function names:  same as variable names.
- Constants:  Use upper-case words separated by underscores.
- Class Names: Use the CapWords convention.
- Package and Module Names: Modules should have short, all-lowercase names. Underscores can be used in the module name if it improves readability. Python packages should also have short, all-lowercase names, although the use of underscores is discouraged.

NB: If a function argument's name clashes with a reserved keyword, it is generally better to append a single trailing underscore rather than use an abbreviation or spelling corruption. Thus class_ is better than clss. (Perhaps better is to avoid such clashes by using a synonym.)