# How to write a Discord Sigma rule
## What is a Discord Sigma rule

Discord Sigma is closely built around [sigma rules](https://sigmahq.io/). Instead of analyzing and matching log data, Discord Sigma evaluates Discord structures against specified rules.
Each rule lives in its own `.yml` file, combining informational fields with detection syntax.

## Anatomy of a Discord Sigma rule

An example rule could look like this:

```yml
# ./rules/malicious_user_pattern.yml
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

## Detection logic

Each rule has a `detection` key, which holds a set of named properties as well as a `condition` key with a boolean expression including those named properties.

> [!NOTE]  
> Stub

