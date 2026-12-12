# pi-theme-blooming-ilacs

Blooming Ilacs theme for Pi.

## Install

Install the theme as a Git-backed Pi package:

```bash
pi install https://github.com/gee666/pi-theme-blooming-ilacs.git
```

Then select `blooming-ilacs-pi` from `/settings` → **Theme**. Pi defaults to
`system` (the terminal's colors); installing this package does not select it.

## Terminal background

A Pi theme only colours the characters Pi draws, so the terminal's own default
background stays visible around Pi's output. The package therefore ships a small
extension (`extensions/blooming-ilacs-background.ts`) that paints the terminal
itself with the theme's `export.pageBg`, `colors.text` and `colors.accent` values
using OSC 11/10/12, and resets them (OSC 111/110/112) when you switch to another
theme or Pi exits.

The extension starts after Pi initializes its interactive terminal and follows
Pi's active theme, including project and command-line overrides. It does not
change terminal colors in print, JSON or RPC mode.

It needs a terminal that honours OSC colour changes, such as Windows Terminal,
GNOME Terminal/VTE, xterm, kitty, WezTerm, Alacritty or iTerm2.

### Windows PowerShell

PowerShell is the shell, not the terminal. Run it inside **Windows Terminal**
rather than the legacy Windows Console Host, which does not support all the OSC
colour changes this extension needs. Update the whole Pi package, not just the
theme JSON, so the background extension loads too.

For matching colours even when OSC changes are unavailable or disabled, install
the included [Windows Terminal colour scheme](windows-terminal/blooming-ilacs.json):

1. Open Windows Terminal's settings JSON with `Ctrl+Shift+,`.
2. Add the object from that file to the top-level `schemes` array.
3. Add these properties to your PowerShell profile in `profiles.list`:

   ```json
   "colorScheme": "Blooming Ilacs",
   "adjustIndistinguishableColors": "never",
   "opacity": 100,
   "useAcrylic": false
   ```

Remove any profile-level `background`, `foreground` or `cursorColor` overrides
that would replace the scheme. This sets the background to `#111111` and normal
text to the softer `#BDAE9D`, not white. The profile scheme stays in effect outside
Pi too; remove `colorScheme` to return to your previous scheme.

If Pi's text still differs, test truecolor detection from PowerShell:

```powershell
$env:PI_TRUE_COLOR = "1"
pi
```

On current Pi versions you can instead merge `"terminal": { "trueColor": true }`
into Pi's `settings.json`. Use this only in a truecolor-capable terminal. A Pi
terminal setting takes precedence over the environment variable.

### WSL text and panel colors

Pi can render the same theme differently on Windows and WSL. On Windows it
automatically enables truecolor. In WSL, `TERM=xterm-256color` without
`COLORTERM=truecolor` or another recognized terminal hint selects 256-color
mode. Pi then approximates every RGB text and panel color with a palette index.
Changing OSC defaults or the Windows Terminal scheme does not fix those panels.

In a truecolor-capable terminal, test from WSL with:

```bash
PI_TRUE_COLOR=1 pi
```

For a persistent fix on current Pi versions, merge this into Pi's settings:

```json
{
  "terminal": {
    "trueColor": true
  }
}
```

Or run the opt-in setup command from this package's directory:

```bash
npm run configure:truecolor -- ~/.pi/agent/settings.json
```

The command preserves other settings and writes through symlinks used to share
settings with Windows. Close Pi before running it, then restart Pi. It does not
run automatically on installation because not every WSL terminal supports RGB.
To undo it, remove `terminal.trueColor` or set it to `"auto"`. A project
`.pi/settings.json` override takes precedence over the user setting, and settings
take precedence over `PI_TRUE_COLOR`.

If colors still differ in Windows Terminal, apply the profile settings above to
the WSL profile too, especially `adjustIndistinguishableColors: "never"`.

### GNU screen

With `TERM=screen-256color`, Pi uses 256 colors even if the outer terminal
sets `COLORTERM=truecolor`. Only if screen and the outer terminal support
truecolor, opt in with `PI_TRUE_COLOR=1` or `terminal.trueColor: true` as above.
This affects Pi's text and panels, not whether screen forwards the OSC color
changes used for the terminal background, foreground and cursor.

## Update

Update installed Pi packages, including this theme:

```bash
pi update --extensions
```

## Tests

Run `npm run test:evergreen` with Node.js 22.19 or newer and Python 3 on a
POSIX host. It runs syntax/type checks, unit tests, Pi SDK integration tests,
and global CLI e2e tests. See [EVERGREEN.md](EVERGREEN.md) for intent and coverage.
Set `EVERGREEN_PI_BIN` to the installed global Pi executable (default: `pi` on
PATH). `EVERGREEN_E2E_MODEL` supplies the model selection; these theme tests make
no model calls and need no credentials.

Unit tests cover exact OSC sequences, active-theme changes, cleanup, the Windows
Terminal scheme and opt-in truecolor setup. Integration tests load the package
through Pi's resource loader and protect its palette, theme following and reload
cleanup. E2e tests start RPC, JSON and print sessions with terminal and redirected
stdout, ensuring no terminal color controls leak into noninteractive output.
Pi always receives `/dev/null` stdin. This prevents interactive CLI testing, so
interactive lifecycle coverage uses the SDK with a substituted terminal boundary.
Artifacts stay under ignored `tmp/theme-e2e-*`. Real emulator appearance, keyboard
flows and exit/reset handling still need manual interactive checks.

## Pi compatibility and validation

Only the latest stable `@earendil-works/pi-coding-agent` release is a test target. Older Pi versions are not part of the test policy. Before every release, resolve `@latest` again, rerun the checks below, and update this record with the exact version actually checked and any validation limits.

Tested against Pi 1.10.0

Evergreen validation uses the global Pi 1.10.0 CLI and its matching SDK. It covers
eight terminal/background unit tests, five truecolor configuration tests,
JavaScript syntax, strict extension typechecking, theme schema/loading, quote
color under GNU screen detection, package resource discovery, SDK lifecycle
dispatch and noninteractive CLI output.
Typechecking skips dependency declaration checks. These checks inspect color
values, actual output bytes and lifecycle events, not visual emulator behavior.

The peer dependency minimum is `>=1.10.0`, the version checked here, rather than an unbounded wildcard. That floor does not mean every later release has been tested. Only the latest stable release is a test target.

Use Node.js 22.19 or newer for Pi 1.10.0 validation. Provision the latest matching Pi SDK, TypeScript and Node types under `tmp/pi-validation/node_modules` for development validation. Tests never install another CLI runtime. Set `EVERGREEN_PI_BIN` to the supplied global executable (or leave it unset to use `pi` on PATH); the validator checks both its version and the SDK version against npm's latest release. `npm test` validates SDK loading, runs strict extension typechecking, and then runs the unit tests. Nothing is installed as a shipped runtime dependency:

```sh
npm run test:evergreen
```

Use `npm run test:unit` for the dependency-free unit-only check. `test:pi` needs registry access for its version check and uses Pi's internal validation entry points, which may change in a later release. These are SDK-only checks; all end-to-end sessions use the global CLI. No linter or build step is configured.

## Remove

```bash
pi remove https://github.com/gee666/pi-theme-blooming-ilacs.git
```
