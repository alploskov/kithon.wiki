**tpy-lang** is DSL based on yaml and jinja2 used to create syntax translation rules, macros.

### Core elements

To add a syntax translation rule, the following construction is used:
```yaml
name_of_construction: "{{part1}} {{part2}}"
```

for example name in php:

```yaml
name: "${{name}}"
```
[Here you can find a list of root elements and their parameters](https://github.com/alploskov/transPYler/wiki/List-of-core-elements)

### Macros
These are special functions created using tpy-lang in the configuration files. The result of their execution is code in the target language.

Syntax:

```yaml
macros_name:
  args: []
  code: "Jinja code"
  side_effect: "Python code"
  alt_name: ""
  type: ""
  ret_type: ""
```
### Attributes

### Modules
### Operators overloading
