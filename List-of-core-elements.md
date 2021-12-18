## List of core elements with their parameters:
### Expressions
#### name 
 - name 
 - ctx - "store" or "load"
---
#### Int, Str, Bool
 - val
---
#### Float
 - val
 - parts - result of math.modf
---
#### bin_op - all binary operations, such as comparison, logical and mathematical operations
 - left
 - right
 - op

binary operations can be overloaded

---
#### un_op - unary openrations
 - op
 - el

unary operations can be overloaded

---

#### callmethod
---
#### getattr
---
#### callfunc
---
#### new
---
#### List
---
#### Tuple
---
#### Dict
---
#### index
---
#### slice
---

### Blocks
#### expr
---
#### class
---
#### init
---
#### attr
---
#### method
---
#### set_attr
---
#### new_attr
---
#### new_var
---
#### new_key
---
#### global
---
#### nonlocal
---
#### assignment_by_key
---
