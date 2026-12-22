# RegexPick

Paste text, select the part you want, and get regex suggestions from strict to general.

- **Several texts:** paste more texts with **+ Text**, or upload or drop text files (logs, CSV, JSON and so on). Each becomes an editable tab, you can pick examples from any of them, and every suggestion is checked against all of them.
- **Capture** a selection (or just copy it with Ctrl/Cmd+C) to use it as the example.
- **+ Example** adds more examples so it can learn what changes and what stays the same.
- **Exclude** inside an example: at the start or end it becomes context (lookbehind/lookahead); in the middle it is matched but left out of the capture groups. Outside your examples it means "must not match".
- **Placeholder** swaps part of an example for a capture group (digits, number, word, letters, no spaces, anything, or your own regex), optionally named.

Each suggestion shows whether it hits all your examples, avoids excluded text, and how many matches it has. Click one to highlight its matches and see a table of matches and groups, or tweak it in the tester. Copy as JavaScript, Python or `grep -E`.

Single-file app: `index.html` (vanilla JS + Tailwind CDN). Everything runs in the browser.
