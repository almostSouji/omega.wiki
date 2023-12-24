# Loading omega rules into the rule engine

## The cache

When it comes down to it, a rule cache is just a base JavaScript Map structure mapping the file name to the Rule structure (`Map<string, Rule>`). You can import the `Rule` type from `omega-rules` to build custom rule caches.

The repository has a `createRuleCache()` function to obtain such a Map, which is globally accessible through `getRuleChache()` afterward. You can also manually obtain it through tsyringe with the exported `kRules` key.

> [!NOTE]  
> For now, this just provides one single Map. If you want a more complex rule cache setup, build your caches from scratch. They are just Maps.

## Loading rules

### Local rules

The easiest way to get started is by introducing a `rules/` folder in your project and manually filling it with the rules you want to apply. Use the `loadRulesInto()` method providing a string containing the rules directory path and a reference to the cache to fill.

> [!NOTE]  
> This method will resolve subdirectories starting at the provided path!

### Remote rule repositories

If you want to collaborate on rules and use them across projects, you can host the rules in GitHub repositories as well! To load remote rule repositories, use the `loadRuleRepositoryInto()` method and provide the repository owner, name, the path to start looking for rules and a reference to the rules cache to fill. To make it clear: Rule repositories are just public GitHub repositories that include `.yml` rule files.

> [!NOTE]  
> This method will resolve subdirectories starting at the provided path, if you wish to start looking at the root, use `""`!