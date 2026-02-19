# Statements

JSONScript allows statements. These are reserved keywords that aren't allowed as variable names.

### let - assign a variable

```json
{ "let": { "name": "x", "type": "int", "value": 5 } }
```

The `value` can be any expression:

```json
{ "let": { "name": "x", "type": "int", "value": {"add": ["x", 1]} } }
```

### print - print a value

```json
{ "print": "x" }
{ "print": {"string": "hello"} }
{ "print": {"add": ["x", 1]} }
```

### return - return a value from a function

```json
{ "return": "x" }
{ "return": {"add": ["a", "b"]} }
```

### length - get the length of an array

```json
{ "length": "x" }
```

### get - get an array item at a specified index

```json
{ "get": {"array": "nums", "at": 0} }
{ "get": {"array": "nums", "at": "i"} }
```

***


### call - call a function as a statement (ignoring return value)

```json
{
  "call": {
    "namespace": "Math",
    "function": "Add",
    "args": {"a": 3, "b": 4}
  }
}
```

`call` can be placed anywhere that types are accepted as long as the function has a return value, or it will throw a compile time exception