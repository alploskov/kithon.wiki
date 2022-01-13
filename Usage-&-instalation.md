## Instalation
```bash
pip install kithon
```

## Basic usage: 
```bash
kithon [OPTIONS] COMMAND [ARGS]...
```
Commands:

  [gen](#transpilation)  Transpile python code into chose language

  [new](#)  Create template for new language

## Transpilation
```bash
kithon-gen [OPTIONS] FILE
```

or

```bash
kithon gen [OPTIONS] FILE
```
### Options:

  -t, --templ Names of template file

  -o, --out Output file, default: (stdout)

  -l, --lang Marking the entrance language (py, hy, coco) if the name ends with 'x', pyxl will be used

  --target Name of directory with config of target language

### Example
```bash
kithon-gen --target js -t some_macros.tp -o index.js main.py
```