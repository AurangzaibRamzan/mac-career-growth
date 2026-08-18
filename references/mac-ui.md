# Mac UI playbook

Use this playbook for every website interaction.

## Required method

1. Load the `computer-use` skill and use `node_repl` for all UI actions.
2. Import `@oai/sky` once in the session:

   ```js
   globalThis.sky = (await import("@oai/sky")).sky;
   ```

3. Target the user's browser by name. If the task does not identify it, discover running apps and choose the active mainstream browser.
4. Inspect the current state before acting:

   ```js
   var state = await sky.get_app_state({ app: "Google Chrome" });
   nodeRepl.write(state.text);
   ```

5. Prefer accessibility element indexes. Use coordinates only when accessibility data is unavailable and the screenshot clearly identifies the target.
6. After every click, key press, value change, text entry, or scroll, call `get_app_state` again before deciding the next action.
7. Use full state (`disableDiff: true`) when the earlier tree is missing, ambiguous, or no longer understood.

## Navigation and reading

- Navigate only to the URL the user supplied or to links visibly reached from an approved site.
- Search through the website's visible interface or the browser search page. Do not call web-search tools or direct network tools.
- Collect only information visible in the page UI. Preserve source URLs and visible timestamps when available.
- Inspect screenshots when the accessibility tree omits context, media, timestamps, counts, or labels.
- Do not infer a post's age or comment count. If either cannot be verified, mark it ineligible.

## Text entry and submission

- Draft text in chat first. Do not type a draft into a website field before the approval queue is confirmed.
- Avoid newline characters in `type_text`; a website may interpret Return as Submit.
- After approval, open the exact destination again, verify it, enter the approved text, and inspect state before clicking the final button.
- If the button or destination is ambiguous, stop and ask the user rather than guessing.

## Stop conditions

Stop and report the issue when:

- the page asks for a password, CAPTCHA, security challenge, or new persistent permission;
- the account, destination, post, or candidate differs from the approved queue;
- a rate-limit, automation, unusual-activity, or policy warning appears;
- a form includes unexpected personal data, legal terms, payment, or privacy changes;
- the UI cannot verify whether an action succeeded.

