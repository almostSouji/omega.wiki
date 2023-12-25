## What are Omega rules?

Omega rules are a [SIEM](https://en.wikipedia.org/wiki/Security_information_and_event_management) detection format for JavaScript objects. They try to follow the [Sigma rule specification](https://sigmahq.io/sigma-specification/Sigma_specification.html) relatively closely but extend it with some useful modifiers to deal with dates and snowflakes.

## Example use

```ts
import { createRuleCache } from "omega-rules";

const ruleCache = createRuleCache();
await loadRulesInto("../rules", ruleCache);

someEmitter.on("someEvent", (data) => {
  for (const rule of getRuleChache().values()) {
    const result = evaluateOmega(data, rule);
    if (result.matches) {
      // ... rule holds an object variant of the supplied YAML file so you can easily retrieve informational fields
      // and notify relevant parties
    }
  }
}

```


