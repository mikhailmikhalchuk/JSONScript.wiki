# Logic

### if / else

```json
{
  "if": {
    "condition": {"eq": ["x", 5]},
    "then": [
      {"print": {"string": "x is 5"}}
    ],
    "else": [
      {"print": {"string": "x is not 5"}}
    ]
  }
}
```

- `condition` - Any boolean expression
- `then` - Array of statements to run if condition is `true`
- `else` - Optional array of statements to run if condition is `false`

### while

```json
{
  "while": {
    "condition": {"lt": ["x", 10]},
    "body": [
      {"print": "x"},
      {"let": {"name": "x", "type": "int", "value": {"add": ["x", 1]}}}
    ]
  }
}
```

- `condition` - Any boolean expression. Evaluated before each iteration
- `body` - Array of statements to repeat while condition is `true`