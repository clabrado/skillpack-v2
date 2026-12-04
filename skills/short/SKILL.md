---
name: short
description: >-
  One command for "Give me a /readout in /pe": the six-question verified
  status readout of the current work, written in plain English, short and
  direct. Printed to the console only. Triggers: "/short", "short readout",
  "give me the short version", "readout in plain english".
---

# /short — a /readout in /pe

This skill is the fixed prompt Chris would otherwise type:

> Give me a /readout in /pe

## Do this

1. Invoke the `readout` skill with the argument `in /pe`. If Chris wrote text
   after `/short`, that text names the work to report on: pass it first, then
   `in /pe`.
2. Follow the `readout` skill in full: the six questions, in order, and every
   claim in questions 1 and 2 checked again this turn, not remembered.
3. Write the answer by the `pe` rules: plain English, no analogies, shorter,
   direct, numbers over adjectives. Each internal name gets a plain phrase that
   says what it does, or it does not appear.
4. Print it to the console. Do not text it. Chris asks for a text when he
   wants one.

## What does not change

The evidence bar. Plain and short binds the words, not the checks: verified
against assumed, "I do not know", and every risk or mistake stay in.

## Not this skill

- A raw dump of sessions, board counts and service state: `/status`.
- A plain re-statement of the last answer only: `/pe`.
