# regex-tester

A JS skill for [Google AI Edge Gallery](https://github.com/google-ai-edge/gallery) that tests a regular expression pattern against a string and returns all matches and capture groups.

## File structure

```
regex-tester/
├── .nojekyll
├── SKILL.md
└── scripts/
    └── index.html
```

## Installation

1. Host this repo on GitHub Pages (see below).
2. In AI Edge Gallery → Agent Skills → Load from URL, enter:
   ```
   https://<your-username>.github.io/<your-repo>/SKILL.md
   ```

## Hosting on GitHub Pages

1. Push this folder to a GitHub repository.
2. Go to **Settings → Pages → Source** and set it to `main` branch, root `/`.
3. Wait ~1 min for deployment. Your skill URL will be:
   ```
   https://<username>.github.io/<repo>/SKILL.md
   ```

> **Important:** The `.nojekyll` file is required so GitHub Pages serves `SKILL.md` as raw text instead of rendering it as HTML.

## Example usage in Gallery

- "test regex `(\d+)` against 'order 123 and item 456'"
- "does `\b[A-Z]\w+\b` match anything in 'Hello world, Meet Alice'?"
- "find all emails using `[\w.]+@[\w.]+` in this text"

## Output schema

```json
{
  "result": {
    "pattern": "string",
    "flags": "string",
    "input": "string",
    "totalMatches": 2,
    "matches": [
      {
        "match": "123",
        "index": 6,
        "groups": [],
        "namedGroups": null
      }
    ]
  }
}
```
