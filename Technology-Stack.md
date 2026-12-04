# Kriya Stack Technology Stack

_Snapshot: `main` at commit [`4cad8a8`](https://github.com/breierron/kriyastack/commit/4cad8a822ed9ecacf2b17797b1f9a8cf2c20ff42). This describes the current app, not planned architecture._

## Application

- **Static browser app:** HTML, CSS, and JavaScript. `index.html` loads the styles and scripts directly. There is no framework, build step, or project-provided server.
- **Activity data:** JavaScript renders and manages planned and completed activities. Browser `localStorage` uses the key `kriyaStack.activities.v1`.
- **Strava import:** The app reads a user-selected activity CSV in the browser. This is a file import, not a Strava API integration.

## Development and tests

The repository has no package manifest or dependency-install step. Its documented tests are Windows Script Host scripts:

- `cscript.exe //nologo tests\strava-import.test.js`
- `cscript.exe //nologo tests\vidya-agent.test.js`

The project does not specify minimum browser, Windows, or Windows Script Host versions.

## Not part of the current stack

The repository does not specify a server, database, cloud storage, authentication, environment variables, or secrets. Do not infer future architecture from this page.

## Sources

- [README](https://github.com/breierron/kriyastack/blob/4cad8a822ed9ecacf2b17797b1f9a8cf2c20ff42/README.md), [index.html](https://github.com/breierron/kriyastack/blob/4cad8a822ed9ecacf2b17797b1f9a8cf2c20ff42/index.html), [app.js](https://github.com/breierron/kriyastack/blob/4cad8a822ed9ecacf2b17797b1f9a8cf2c20ff42/app.js), [strava-import.js](https://github.com/breierron/kriyastack/blob/4cad8a822ed9ecacf2b17797b1f9a8cf2c20ff42/strava-import.js), and [tests](https://github.com/breierron/kriyastack/tree/4cad8a822ed9ecacf2b17797b1f9a8cf2c20ff42/tests).
- MDN, [Window.localStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage), accessed 2026-12-04. MDN notes that behavior for pages opened via `file:` URLs is undefined and may vary by browser.
- Microsoft Learn, [cscript](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/cscript), accessed 2026-12-04.
