# Running Programs

```bash
jsonscript run <file.json>                             # compile and run a single file
jsonscript run <directory> --entry Namespace.function  # compile all files in directory and run entry point
jsonscript build <file.json|directory>                 # compile to .jsc bytecode
jsonscript exec <file.jsc> --entry Namespace.function  # run pre-built bytecode
```

The `--debug` flag can be added to any command to print the stack and other related info to help debugging. The entry file must have one arbitrary `string[]` parameter for arguments, and must have no return type.

If you have not packaged the language, you may use `dotnet run --` in place of `jsonscript` in the CLI.