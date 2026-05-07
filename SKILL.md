---
name: regex-tester
description: Test a regular expression pattern against a string and return all matches and capture groups.
---

# Regex Tester

## Instructions

When the user wants to test a regex pattern against a string, call the `run_js` tool with the following exact parameters:

- script name: index.html
- data: A JSON string with the following fields:
  - pattern: String. The regular expression pattern (without delimiters).
  - flags: String. Optional regex flags such as "g", "gi", "gm". Defaults to "g" if not provided.
  - input: String. The text to test the pattern against.

## Example triggers

- "test regex /(\d+)/ against 'abc 123 def 456'"
- "does the pattern \w+ match 'hello world'?"
- "find all email addresses in this text using regex"
- "regex match [A-Z]+ on 'Hello World'"
