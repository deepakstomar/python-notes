# Reserved Words

Python has a set of reserved words, also known as keywords, that have special meaning and cannot be used as identifiers (e.g., variable names). As of Python 3.10, there are 35 keywords.

- True, False, None
- and, or, not, is
- if, else, elif
- for, while, break, continue, return, in, yield
- try, except, finally, raise, assert
- import, from, as, class, def, pass
- globla, nonlocal, lambda, del, with

Here is a categorized list for better understanding:

### Boolean & Null Values

- True
- False
- None

### Logical Operators

- and
- or
- not
- is
- in

### Conditional Statements

- if
- elif
- else

### Loops & Loop Control

- for
- while
- break
- continue

### Function-Related

- def
- return
- yield
- lambda

### Exception Handling

- try
- except
- finally
- raise
- assert

### Class & Object-Oriented Programming

- class
- pass
- del

### Modules & Imports

- import
- from
- as

### Scope

- global
- nonlocal

### Context Management

- with

---

## Check All Keywords in Python

Python provides a built-in module called keyword to list all reserved words:

```python
import keyword

# Print all Python reserved keywords
print(keyword.kwlist)

# Total count
print(f"Total keywords: {len(keyword.kwlist)}")
