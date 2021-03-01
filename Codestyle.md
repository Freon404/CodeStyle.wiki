Welcome to the CodeStyle wiki!
# PEP 8

# Indentation
Use 4 spaces per indentation level.
```python
# Aligned with opening delimiter.
foo = long_function_name(var_one, var_two,
                         var_three, var_four)

# Indentation of lists
my_list = [
    1, 2, 3,
    4, 5, 6,
]

# Indentation of conditions
if (this_is_one_thing 
         and that_is_another_thing 
         and condition_3):
    do_something()
    func()
    func2()


# Arithmetic operators indetation
income = (gross_wages
          + taxable_interest
          + (dividends - qualified_dividends)
          - ira_deduction
          - student_loan_interest)
```


 
# Max line length
Max line length - 120 symbols

	    



# Blank lines(BL):
- One BL at the end of the file
- Two BLs between top-level function and class definitions
- One BL between methods
- One BL for logical separation in code

# Imports
```python
# Correct:
import os
import sys
```
```python
# Correct
from unittest import (
    TestCase,
    Mock
)
```
# Import order:
- Standard library imports.
- Related third party imports.
- Local application/library specific imports.

# Whitespace in Expressions and Statements:
- Immediately inside parentheses, brackets or braces:
```python
spam(ham[1], {eggs: 2})
```
- Don't use spaces around the = sign when used to indicate a keyword argument, or when used to indicate a default value for an unannotated function parameter:
```python
def long_function_name(var_one=0, var_two='two'):
    pass
```

# Docstrings
Text should be starting form new line.
```python
def string_reverse(str1):
    '''
    Returns the reversed String.

    Parameters:
        str1 (str):The string which is to be reversed.

    Returns:
        reverse(str1):The string which gets reversed.   
    '''
```

# Naming Conventions
- variables_and_func_name
- no single-letter variables: x, a. Exception: in comprehensions, i, j
- ClassName
- CONSTANT_NAME
- trailing underscore when using reserved words: list_, class_
# Type Annotations
- we should use **typing** library
```python
def greeting(name: str) -> str:
    return 'Hello ' + name
```

# Additional recommendations:
- try block shouldn't be too broad
- don't use else if else close is empty
```python
# Correct
def bar(x):
    if x < 0:
        return None
    return math.sqrt(x)

# Wrong:
def foo(x):
    if x >= 0:
        return math.sqrt(x)
    else:
        return None

```
- use isinstance instead of type
```python
# Correct:
if isinstance(obj, int):
# Wrong:
if type(obj) is type(1):
```
- 
```python
# Correct:
if greeting:

# Wrong:
if greeting == True:
Worse:
# Wrong:
if greeting is True:
```
- use f-strings for string operations(formating, concatenation, etc)