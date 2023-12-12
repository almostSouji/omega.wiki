## What is a rule

This project is closely built around and on top of [sigma rules](https://sigmahq.io/). Instead of analyzing and matching log data, this project allows the evaluation of arbitrary JavaScript objects, which requires some extensions in [[value modifiers|value modifiers]]
Each rule lives in its own `.yml` file, combining informational fields with detection syntax.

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

It can be broken down into [[information fields|rule fields]] and [[detection logic|detection logic]].