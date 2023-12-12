# How to write a Discord Sigma rule
## What is a Discord Sigma rule

Discord Sigma is closely built around [sigma rules](https://sigmahq.io/). Instead of analyzing and matching log data, Discord Sigma evaluates Discord structures against specified rules.
Each rule lives in its own `.yml` file, combining informational fields with detection syntax.

## Anatomy of a Discord Sigma rule

An example rule could look like this:

```yml
# ./rules/sharkhaters_anonymous.yml
title: Sharkhaters anonymous
id: 2f4eb6e6-5900-40ea-8f46-8cd2b9866f54
status: test
description: Detects users associated with the raid group Shark Haters Anonymous found around shark meta servers
references:
  - https://en.wikipedia.org/wiki/Shark
author: @souji
date: 2023/11/27
tags:
  - tlp.clear
detection:
  namepattern:
    username|endswith: hater
  avatarhash:
    - f607f494c
    - f72f67fb0
  condition: avatarhash and namepattern
falsepositives:
  - Unknown
level: medium
```

It can be broken down into information fields and detection logic.

## Fields

> [!IMPORTANT]  
> **MUST** `title`: Short title describing the rule (min 1, max 256)

> [!IMPORTANT]
> **MUST** `detection`: Detection section, see below


> [!IMPORTANT]
> **MUST** (if applicable) `related`: List of records for related rules (when derived, changed, superseding, etc.). Omit if not applicable.   
> `type` relation type of the referenced rule `derived | obsoleted | merged | renamed | similar`
>  
> ```yml
> related:
>   - id: 08fbc97d-0a2f-491c-ae21-8ffcfd3174e9
>     type: derived
>   - id: 929a690e-bef0-4204-a928-ef5e620d6fcc
>     type: obsolete
> ```

> [!IMPORTANT] 
> **MUST** `modified`: When one of the following changed: detection section, level, deprecation status, title

<details>
<summary>Recommended optional fields</summary>

**SHOULD** `id`: UUID ([generator](https://www.uuidgenerator.net/version4))   
The `id` attribute should change in case of major rule changes (detection logic), derivation of a new rule, merge of rules

**SHOULD** `description`: A longer description of the document, should start with "Detects" (max. 65,535 characters)

**SHOULD** `level`: Threat level: `informational | low | medium | high | critical`

</details>

<details>
<summary>Other optional fields (any arbitrary fields are generally ignored but returned)</summary>

**CAN** `status`: Rule stability status: `unsupported | deprecated | experimental | test | stable`

**CAN** `references`: A List of external references that explain this rule and its use

**CAN** `author`: Rule author

**CAN** `date`: Rule creation date `yyyy/mm/dd`

**CAN** `modified`: When the rule was last modified `yyyy/mm/dd`

**CAN** `fields`: Data fields that could be interesting for further analysis 

**CAN** `falsepositives`: A list of false positives that may occur 

**CAN** `tags`: Namespaced tags, for example [`tlp.clear`](https://www.first.org/tlp/) (mitre CVE `cve.1.1`, STP `stp.1`, CAR `car.2016-04-05`, let's be real. It's doubtful that anything but TLP becomes relevant for this project)
</details>

## Detection logic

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

# String wildcards

- `?`: Wildcard a single character (example: `f?o` will match "foo", "fxo" etc.)
- `*`: Unbounded wildcard (example: `f*o` will match "foo", "fxyzo" etc.)

> [!NOTE]  
> String wildcards work with most value modifiers

# Property key accessors

Contrary to sigma rules, this project has to deal with nested javascript objects, hence allowing property accessors is vital.   
You can access nested properties by `.` notation: `key.prop.subprop`. For example `author.username|startswith: foo` could evaluate a message against its author's username.

# Value modifiers
## String modifiers

- `key|contains`: wrap the value in unbounded wildcards
- `key|startswith`: append unbounded wildcard
- `key|endswith`: prepend unbounded wildcard
- `key|date`: transform the string to a date and apply further date modifiers (see section below)
- `key|re`: interpret the value as a regular expression (`?`, `*` are also interpreted within the context of the regular expression, not as rule wildcards)

## Dates
> [!WARNING]  
> Date conversion is experimental.

> [!IMPORTANT] 
> Patterns in the `yyyy/dd/mm` format are evaluated as UTC!   
> Time values are assumed to arrive in [ISO:8601](https://en.wikipedia.org/wiki/ISO_8601)

- `key|date|sameday`: date is on the same day (year, month, date match)
- `key|date|before`: value is before the specified date (ms precision)
- `key|date|after`: value is after the specified date (ms precision)

> [!NOTE] 
> If you need more complex matching, consider using wildcards to evaluate days as a [ISO:8601](https://en.wikipedia.org/wiki/ISO_8601) string instead.   

## Numbers
- `key|lt` `key|<`: evaluate the number to be lesser than the specified value
- `key|lte` `key|<=`: evaluate the number to be lesser than or equal to the specified value
- `key|gt` `key|>`: evaluate the number to be greater than the specified value
- `key|gte` `key|>=`: evaluate the number to be greater than or equal to the specified value
