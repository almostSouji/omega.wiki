## What are Omega rules?

Omega rules are a [SIEM](https://en.wikipedia.org/wiki/Security_information_and_event_management) detection format for JavaScript objects. They try to follow the [Sigma rule specification](https://sigmahq.io/sigma-specification/Sigma_specification.html) relatively closely but extend it with some useful modifiers to deal with dates and snowflakes.

## Example use

```ts
import { createRuleCache, loadRulesInto, loadRuleRepositoryInto, getRuleCache, evaluateOmega } from "omega-rules";

const ruleCache = createRuleCache(); // initialize the rule cache
await loadRulesInto("../rules", ruleCache); // fill it with local rules...
await loadRuleRepositoryInto("ownername", "repositoryname", "path/to/rulesfolder", ruleCache); // or load rules from a GitHub rules repository

someEmitter.on("someEvent", (data) => {
  for (const rule of getRuleChache().values()) { // iterate the rule cache or get specific rules based on execution context
    const result = evaluateOmega(data, rule); // evaluate data against a rule
    if (result.matches) {
      // ... the result holds an object variant of the supplied YAML file so you can easily retrieve informational fields
      // and notify relevant parties
    }
  }
}

```

## Interested?

If this sounds useful to you, you can find further information about writing rules and how they are evaluated in this wiki

> [!WARNING]
> This is more of a proof of concept and not optimized for use at scale, so use it at your own risk!   
> Despite writing tests for rule evaluation and validation, I cannot guarantee that there aren't edge cases I have forgotten about.   
> I wrote this to better understand detection logic and use this in my own, very limited, scope.   
> That being said if you want to contribute tests, extensions, or code improvements, feel free!
