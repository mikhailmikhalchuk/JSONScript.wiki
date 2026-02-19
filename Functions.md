# Functions
Functions may be defined inside the `functions` array of a JSON file:

```json
{
  "name": "Add",
  "type": "int",
  "params": [
    {"name": "a", "type": "int"},
    {"name": "b", "type": "int", "default": 10}
  ],
  "locals": [
    {"name": "result", "type": "int"}
  ],
  "body": [
    ...
    {"return": "result"}
  ]
}
```

- `name` - The function name. The full name will be `Namespace.FunctionName`
- `type (optional)` - The type of the function. If not defined, the function will be void. A return value is expected from typed functions
- `params` - The list of parameters the function accepts
- `locals` - List of local variables used inside the function
- `body` - Array of statements to execute

### Parameters

Parameters are declared with a `name` and `type`. A `default` value can be provided, which will be the default value of the parameter if none is provided.

```json
"params": [
  {"name": "a", "type": "int"},
  {"name": "b", "type": "int", "default": 10}
]
```

### Return Values

A function can return a value using the `return` statement:

```json
{ "return": { "add": ["a", "b"] } }
```

***

## Calling functions

Function calls use named arguments passed as a JSON object:

```json
{
  "call": {
    "namespace": "Math",
    "function": "Add",
    "args": {"a": 3, "b": 4}
  }
}
```

You MUST explicitly name parameters when passing them through; the order does not matter as long as they are provided. Attempting to use functions that are void in expressions will result in a compile time error.