> Sourcetrail is an interactive source explorer that simplifies navigation in existing source code. Sourcetrail's aim is to give answers to all your questions about your source code. 

You can find their documentation [here](https://www.sourcetrail.com/documentation).

Buck (and therefore Buckaroo) can integrate with Sourcetrail via a compilation-database.

## Setup

To generate the `compile_commands.json` file, use the compilation-database flavor:

```bash
buck build //:app#compilation-database --out compile_commands.json
```

(Replace `//:app` with the target you wish to inspect)

Next, follow the [Sourcetrail documentation](https://www.sourcetrail.com/documentation) and choose the "Create a C/C++ Source Group from Compilation Database" flow. 