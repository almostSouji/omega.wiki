The library provides the `validateRule()` (for objects) and `validateYamlRule()` (for YAML strings) methods to simplify validating rules against the Omega specification.

The result will include a `.valid` property for easy validation, along with `.errors` (if `.valid` is `false`) and optionally `.warnings`. Errors come with specific types in the format of a discriminated union, warnings are just strings.

Errors are considered breaking and will likely result in errors during rule validation. Warnings pertain to issues like duplicate keys, unused properties in the detection logic, and misuse of the recommended standard informational fields. Ignoring these will not have any effect on the rule being evaluated.

```ts
const rule = getRulecache().get("rule_key");
const validationResult = validateRule(rule);

if (!validationResult.valid) {
    console.log(validationResult.errors)
}

if (validationResult.warnings) {
   console.log(validationResult.warnings)
}

// ...
```

> [!IMPORTANT]  
> Since the result is a union discriminated on the `valid` property, you cannot destructure as `{valid, warnings, errors}` here!
