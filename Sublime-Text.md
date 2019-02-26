Buck (and therefore Buckaroo) can integrate with the [EasyClangComplete plugin](https://niosus.github.io/EasyClangComplete/) for [Sublime Text](https://www.sublimetext.com/). 

## Setup

Make sure you install the [EasyClangComplete plugin](https://niosus.github.io/EasyClangComplete/) first! 

EasyClangComplete can work on a `compile_commands.json` file. Buck can generate this for you using the `compilation-database` flavor. 

If you want code completion for a target called `//:app`, then do: 

```bash
buck build //:app#compilation-database --out compile_commands.json
```

EasyClangComplete should then pick-up this file and enable code-completion. 