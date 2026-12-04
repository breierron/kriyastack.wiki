# Local Setup and Development

_For the current browser-app snapshot at `main` commit [`4cad8a8`](https://github.com/breierron/kriyastack/commit/4cad8a822ed9ecacf2b17797b1f9a8cf2c20ff42)._

## What you need

- **To run the app:** a browser. The repository does not specify a supported browser list or minimum version.
- **To get/update the project:** Git.
- **To run the documented tests:** Windows with `cscript.exe` / Windows Script Host.
- No package manager, dependencies, environment variables, credentials, or project-specific server setup are required by the repository.

## Get and run it

```powershell
git clone https://github.com/breierron/kriyastack.git
Set-Location kriyastack
Start-Process .\index.html
```

The README documents opening `index.html` directly. One caveat: MDN says `localStorage` behavior for `file:` URLs is undefined and browser-dependent. The project does not provide a local web-server command; if browser storage is unreliable when opening the file directly, use a local server you already trust.

## Run tests

From the repository root on Windows:

```powershell
cscript.exe //nologo tests\strava-import.test.js
cscript.exe //nologo tests\vidya-agent.test.js
```

These are script/configuration tests, not browser UI or end-to-end tests. The repository does not document a test method for other operating systems.

The Strava test can optionally parse a sample export CSV:

```powershell
cscript.exe //nologo tests\strava-import.test.js "C:\path\to\activities.csv"
```

## Data and Strava import

- Activities are stored in the browser’s local storage under `kriyaStack.activities.v1`; there is no server sync or project-provided backup.
- To import runs, use a downloaded Strava activity CSV in the app. The repository does not configure Strava API access or require Strava credentials.
- Clearing browser data or changing browser/storage context may make locally stored activities unavailable.

## References

- [README](https://github.com/breierron/kriyastack/blob/4cad8a822ed9ecacf2b17797b1f9a8cf2c20ff42/README.md), [app.js](https://github.com/breierron/kriyastack/blob/4cad8a822ed9ecacf2b17797b1f9a8cf2c20ff42/app.js), [strava-import.js](https://github.com/breierron/kriyastack/blob/4cad8a822ed9ecacf2b17797b1f9a8cf2c20ff42/strava-import.js), and [tests](https://github.com/breierron/kriyastack/tree/4cad8a822ed9ecacf2b17797b1f9a8cf2c20ff42/tests).
- MDN, [Window.localStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage), and Microsoft Learn, [cscript](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/cscript), accessed 2026-12-04.
