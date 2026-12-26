# One rule for AI agents that use your browser

On 5 December 2026, between two and nine in the morning, my AI agents opened 134 tabs in my Chrome and left about twenty of them open. At 8:55 I gave them a rule: close the tabs you opened. This is that rule, written out so an agent can follow it.

## Paste this into your agent's instructions

In Claude Code that's the file `CLAUDE.md`. In Codex it's `AGENTS.md`.

```text
We share a browser: you, me and any
other agent I'm running.

1. Work in a tab you opened
   yourself. The others belong to
   somebody.
2. Keep a list of the tabs you open.
3. Close each one when you've got
   what you came for. If something
   fails or takes too long, close it
   then.
4. Never close a tab that isn't on
   your list.
5. Don't tell me you've finished
   while one of yours is still open.
```

## If it writes a script to do it

A script that fails halfway never reaches the line that closes the tab. Put that line in `finally` and it runs even then. This works in Playwright and in Puppeteer.

```js
const page = await browser.newPage();
try {
  // the work
} finally {
  await page.close();
}
```
