**tpy-lang** is DSL based on yaml and jinja2 used to create syntax translation rules.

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
#### name 
 - name
---
#### Int, Str, Bool, Float
 - val
---
#### bin_op - all binary operations, such as comparison, logical and mathematical operations
 - left
 - right
 - op
---
#### un_op - unary openrations
 - op
 - el
---

## Macros

## Attributes

## Modules
