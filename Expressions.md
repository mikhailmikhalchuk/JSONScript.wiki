# Expressions

Expressions produce values and can be used anywhere a value is expected.

### Literals

```json
5
2.5
true
false
{"string": "hello"}
```

### Variable Reference

In JSONScript, variables can be accessed in every scope by wrapping them in single quotes:

```json
"x"
```

This, for example, will always refer to the variable 'x', NOT as a string with value "x".

### Arithmetic

Arithmetic operators take an array of operands:

```json
{"add": ["x", 5]}
{"subtract": ["x", "y"]}
{"multiply": [3, 2]}
{"divide": ["x", 4]}
```

Operators may be nested:

```json
{"add": ["x", {"multiply": ["y", 2]}]}
```

### Logical Operators

Logical operators take an array of boolean expressions:

```json
{"and": [{"eq": ["x", 5]}, {"gt": ["y", 3]}]}
{"or": [{"eq": ["x", 5]}, {"lt": ["y", 3]}]}
```

Logical operators may be nested:

```json
{
  "and": [
    {"eq": ["x", 5]},
    {"or": [
      {"gt": ["y", 3]},
      {"lt": ["z", 1]}
    ]}
  ]
}
```

### Comparators

Comparison operators return a `bool`:

```json
{"eq": ["x", 5]}
{"gt": ["x", 5]}
{"lt": ["x", 5]}
```

- `eq` - Equals
- `gt` - Greater than
- `lt` - Less than

### Function Call as Expression

A function call can be used as an expression to capture its return value:

```json
{
  "let": {
    "name": "result",
    "type": "int",
    "value": {
      "call": {"namespace": "Math", "function": "Add", "args": {"a": 3, "b": 4}}
    }
  }
}
```

Most of the provided expressions can be used anywhere that accepts a type as an argument.