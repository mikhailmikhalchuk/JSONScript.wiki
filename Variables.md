# Variables

JSONScript is a statically typed language. This means variables must be assigned a type by compile time.

Variables must be declared in `locals` before use. They are assigned using a `let` statement.

```json
"locals": [{"name": "x", "type": "int"}]

...

{ "let": { "name": "x", "type": "int", "value": 5 } }
```

IMPORTANT: A string like `"x"` used in a JSON file in an expression always refers to the variable `x`. The object format {"string": ...} must be used to define a string constant.