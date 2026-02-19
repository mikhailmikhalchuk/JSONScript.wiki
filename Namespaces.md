Every JSON object must declare a namespace, which help prevent naming conflicts and group functions. Namespaces may span multiple JSON files; however, namespaces may not have the same full method name.

### Allowed:
```json
File Main.json:
{
  "namespace": "MyNamespace",
  "functions": [
    {
      "name": "main"
    }
  ]
}

File Main2.json:
{
  "namespace": "MyNamespace",
  "functions": [
    {
      "name": "main2"
    }
  ]
}
```

### NOT Allowed:
```json
File Main.json:
{
  "namespace": "MyNamespace",
  "functions": [
    {
      "name": "main"
    }
  ]
}

File Main2.json:
{
  "namespace": "MyNamespace",
  "functions": [
    {
      "name": "main"
    }
  ]
}
```