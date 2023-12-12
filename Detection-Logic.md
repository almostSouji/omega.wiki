# Detection logic

Each rule has a `detection` key, which holds a set of named properties as well as a `condition` key with a boolean expression including those named properties.

For example, if you know of a specific name pattern that is used by attackers, you could define the property "the username always ends with 'hater'" like this:

```yml
detection:
 namePattern:
  username|endswith: hater
```
_Note: The name can be arbitrarily chosen (here `namePattern`) but should not contain spaces to not interfere with the condition parsing_

To complete the detection logic, add a condition. This tells the rule engine how to combine and interpret multiple properties

```yml
detection:
 namePattern:
  username|endswith: hater
 condition: namePattern
```
_Note: This is the simplest possible condition, just one property_

If you want to filter false positives or generally narrow down matches you might want to employ more complex conditions:

```yml
detection:
  namePattern:
    - username|endswith: hater
    - username|startswith: nosharks
  avatarHash:
    - f607f494c
    - f72f67fb0
  condition: avatarHash and namePattern
```

Breakdown of the above detection logic:
- The `namePattern` property holds a list of dictionaries with keys and values. These are connected with a logical OR. Accordingly, this property matches usernames that end with "hater" or start with "nosharks"
- The `avatarHash` property holds a list of strings. These are evaluated against the entire structure (not just a specific attribute, like `username` above). Since avatar hashes are included in the full structure, this will match any structures that include `f607f494c` or `f72f67fb0`
- The `condition` is a boolean expression, evaluating to true only if both the detection properties `avatarHash` and `namePattern` evaluate to true.

```yml
detection:
  selection:
    username|endswith: hater
    username|startswith:
     - no
     - shark
  condition: selection
```
Breakdown of the above detection logic:
- The `selection` parameter holds a dictionary with keys and values. Thes are connected with a logical AND.
- Usernames have to end with "hater" AND also start with "no" OR "shark" (compare to the list example just above)

> [!NOTE]  
> Note the difference! A list of dictionaries (same as a list of strings) is connected with OR, while dictionary keys (here) are connected with AND
