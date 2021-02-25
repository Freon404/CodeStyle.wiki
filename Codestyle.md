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
```
```python```

# Indentation of conditions
```python
if (this_is_one_thing and
    	that_is_another_thing and 
    	condition_3):
    do_something()
    func()
    func2()
```

 
# Max line length
Max line length - 120 symbols

	    
# Arithmetic operators indetation

```python
# easy to match operators with operands
income = (gross_wages
          + taxable_interest
          + (dividends - qualified_dividends)
          - ira_deduction
          - student_loan_interest)
```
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