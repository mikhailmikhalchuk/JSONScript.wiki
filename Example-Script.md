# Example Script

```json
File Main.json
{
  "namespace": "Main",
  "functions": [
    {
      "name": "main",
      "params": [{"name": "arguments", "type": "string[]"}],
      "locals": [
        {"name": "nums", "type": "int[]"},
        {"name": "i", "type": "int"},
        {"name": "x", "type": "int"}
      ],
      "body": [
        { "print": { "call": {"namespace": "Main.Helper", "function": "LoopAdd", "args": {"iterations": 5, "toAdd": 4} } } }
      ]
    }
  ]
}
```

```json
File Main.Helper.json:
{
  "namespace": "Main.Helper",
  "functions": [
    {
      "name": "LoopAdd",
      "type": "int",
      "params": [{"name": "iterations", "type": "int", "default": 10}, {"name": "toAdd", "type": "int", "default": 1}],
      "locals": [
        {"name": "nums", "type": "int[]"},
        {"name": "i", "type": "int"},
        {"name": "x", "type": "int"}
      ],
      "body": [
        { "let": { "name": "i", "value": 0 } },
        { "let": { "name": "x", "value": 0 } },
        {
          "while": {
            "condition": { "lt": ["i", "iterations"] },
            "body": [
              { "let": { "name": "x", "value": { "add": ["x", "toAdd" ] } } },
              { "let": { "name": "i", "value": { "add": ["i", 1] } } }
            ]
          }
        },
        { "return": "x" }
      ]
    }
  ]
}
```

These two scripts define a simple loop for addition logic. The `Main.Helper.LoopAdd` function adds `toAdd` to a base variable `iterations` amount of times. `Main.main` then calls it inside its `print` statement, with different arguments than the default provided, and will print the result.