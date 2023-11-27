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

## Information fields

- MUST `title`: Short title describing the rule (min 1, max 256)
- SHOULD `id`: UUID ([generator](https://www.uuidgenerator.net/version4))
- SHOULD `description`: A longer description of the document, should start with "Detects"
- SHOULD `level`: Threat level: `informational | low | medium | high | critical`
- CAN `status`: Rule stability status: `unsupported | deprecated | experimental | test | stable`
- CAN `references`: A List of external references that explain this rule and its use
- CAN `author`: Rule author
- CAN `date`: Rule creation date `yyyy/mm/dd`
- CAN `modified`: When the rule was last modified `yyyy/mm/dd`


export type DiscordSigmaRule = {
  title: string;
  id?: string;
  status?: string;
  description?: string;
  references?: string[];
  author?: string;
  date?: string;
  tags?: string[];
  detection: DSDetectionRecord;
  falsepositives?: string[];
  level?: string;
};

## Detection logic

Each rule has a `detection` key, which holds a set of named properties as well as a `condition` key with a boolean expression including those named properties.

> [!NOTE]  
> Stub

