**tpy-lang** is DSL based on yaml and jinja2 or used to create syntax translation rules, macros. You can also write code in yaml + python and python will be automatically replaced with jinja2 code. 

All template have this parameters:
 - node - is object of class [_node](https://github.com/alploskov/transPYler/blob/b26e320d97eb086394f25d0ee98c91f43f339289/transpyler/node.py#L6)
 - name - name of template or unknown(for macros)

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
