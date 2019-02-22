Buck (and therefore Buckaroo) can integrate with [CLion](https://www.jetbrains.com/clion/) via a compilation database.

If you want code completion for an target called `//:app`, then do: 

```bash
buck build //:app#compilation-database --show-output
```

Buck probably put the file here (check the above command if your path differs):

```bash
cat buck-out/gen/__app#compilation-database/compile_commands.json
```

Then all you need to do is open the `compile_commands.json` file in CLion and you should be good to go.

More information regarding CLion's `compile_commands.json` integration can be found [in their documentation](https://www.jetbrains.com/help/clion/compilation-database.html).