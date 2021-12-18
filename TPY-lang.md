**tpy-lang** is DSL based on yaml and jinja2 used to create syntax translation rules, macros.

## Core elements

To add a syntax translation rule, the following construction is used:
```yaml
name_of_construction: "{{part1}} {{part2}}"
```

for example name in php:

```yaml
name: "${{name}}"
```
### List of core elements with their parameters:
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
#### new_var
---
#### global
---
#### nonlocal
---
#### assignment_by_key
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
#### new_key
---
### Blocks
#### 
---
## Macros

## Attributes

## Modules
