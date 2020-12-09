You can create a JSON config file to define your project's compiler options. Run `bebopc --config` with an explicit path to a config, or by itself to automatically locate the nearest `bebop.json` by recursively searching up the directory tree, similar to `tsconfig.json`.
The [Visual Studio Code extension](https://marketplace.visualstudio.com/items?itemName=rainway.bebop) will automatically use `bebop.json` for compilation if it is present.
```json
{
  "inputFiles": [
  
  ],
  "inputDirectory": "",
  "generators": [
    {
      "alias": "cs",
      "destinationPath": ""
    },
    {
      "alias": "ts",
      "destinationPath": ""
    }
  ]
}
```
* `inputFiles` or `inputDirectory`: The location of your .bop schema files. Relative to the location of the config file itself.
* `generators`: A list of code generator config objects to specify your output targets, structured as follows:
    * `alias`: Defines the output language. Either `"ts"` for TypeScript, `"cs"` for C# or `"dart"` for Dart.
    * `destinationPath`: Output path and filename. Relative to the config file.