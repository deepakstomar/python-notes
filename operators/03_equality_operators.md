# Equality Operators

## `==` and `!=`

```python
10 == 20    #False
10 != 20    #True

# True = 1 and False = 0
1 == True   #True

10 == 10.0  #True

'deepak' == 'deepak' #True

# Equality compatible for non-compatible type
10 == 'deepak'  #False
10 == '10'      #False
```

## Chaining of Equality Operator

1. For result to be `True`, all comparision should return true.
2. For result to be `False`, at least one comparision should return false.

```python
10 == 20 == 30 == 40    #False
10 == 10 == 10 == 10    #True
```
