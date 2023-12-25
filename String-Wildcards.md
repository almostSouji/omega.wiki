# String wildcards

- `?`: Wildcard a single character (example: `f?o` will match "foo", "fxo" etc.)
- `*`: Unbounded wildcard (example: `f*o` will match "foo", "fxyzo" etc.)

> [!NOTE]  
> String wildcards work with most [[value modifiers]], as long as the value is still a string after transformation
