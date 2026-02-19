JSONScript supports the following types:

| Type | Description | Example value |
|------|-------------|---------------|
| `int` | Integer number | `5`, `42` |
| `float` | Floating point number | `2.5`, `3.14` |
| `string` | Text | `{"string": "hello"}` |
| `bool` | Boolean | `true`, `false` |

In JSONScript, strings **must** be passed with the embedded format in order to be treated as a constant.

```json
{ "string": "hello world" }
```