# Email Chronology

Browser-only app that splits forwarded email chains in Outlook `.msg` files into single emails and shows them oldest first. Vanilla JavaScript, built with Vite. Live at emailchronology.com.

## Commands

```bash
git config core.hooksPath .githooks   # once after cloning: the hook stamps the commit date into index.html
npm install
npm run dev                           # port 3000
npm run build
```

There are no automated tests. Check changes in the browser with a `.msg` file. Git ignores `*.msg`; never commit one, because this repo is public.

## Gotchas

- Pushing to `main` deploys the live site.
- Escape email text with `escapeHtml()` before it goes into `innerHTML`. It comes from untrusted files.
- To support a new email format, start with the patterns in `js/boundaryDetector.js`. Check that a single email still isn't split.
- Keep the inline drag-and-drop script in `index.html` ahead of the modules. Production needs it to run first.
