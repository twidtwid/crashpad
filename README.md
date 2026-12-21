# CrashPad

CrashPad reads Apple crash reports and explains what stopped the process and where to look next. Open an `.ips` or legacy `.crash` file from macOS, iOS, Mac Catalyst, or a simulator. Your file stays in the browser tab.

[What changed in v0.3.1](CHANGELOG.md#031---2026-12-20)

## Quick Start

Use [Node.js 26 LTS](https://nodejs.org/en/download) with its bundled npm. CrashPad has no npm dependencies, so you can start it directly from the repository root.

```sh
npm start
```

Open [CrashPad locally](http://127.0.0.1:4173/) and select the [sanitized QLThumbnail example](examples/qlthumbnail.ips). To inspect your own report, drag it onto the page or choose **Open .ips / .crash**.

## Reading a report

- **Crash Story** shows the exception, the termination reason, and which stack frame to inspect first.
- **Root Cause Guide** explains the evidence. For example, `EXC_CRASH (SIGABRT)` describes how the process ended. The Last Exception Backtrace can point to the call that threw the exception.
- **Symbolication Readiness** identifies frames that need a matching dSYM to recover function names.
- **Collection Context** suggests where to find supporting evidence in device logs, Xcode Organizer, or MetricKit.

CrashPad accepts [two-object IPS crash reports](https://developer.apple.com/documentation/xcode/interpreting-the-json-format-of-a-crash-report) with `bug_type` `309`. Other IPS logs, such as stackshots, use different formats. Confirm suspected causes with symbols, a debugger, or additional reports.

## Command-line analysis

Place local `.ips` or `.crash` files in the repository root.

```sh
npm run analyze
```

The command reads the root directory and `examples/`. Check `reports/analysis-summary.md` for results and parse failures. Each successful analysis also produces a `.analysis.json` file in `reports/`.

## Privacy

Files you select or drop stay in the current tab because they are not network uploads. Choose **Forget Report**, reload, or close the tab to clear the report from memory. **Export JSON** and **Copy Summary** run locally.

The server publishes its policy at `/privacy` and aggregate daily counts at `/stats`. It counts visits, analyses by source, parse failures, and print, export, and copy actions. These counters exclude IP addresses, user agents, file names, report contents, stack traces, and identifiers.

Keep reports and exports private. They can contain process paths, bundle identifiers, incident IDs, and stack traces. Git ignores crash logs in the repository root and generated `reports/` output. Reserve `examples/` for sanitized public samples.

## Development

Run `npm run ci` for syntax checks and the full test suite, or `npm test` for tests alone. CI covers Node.js 22, 24, and 26.

The [parser tests](test/crashParser.test.mjs) read two synthetic reports from `test/fixtures/`. The server lists only the QLThumbnail demo.

| Fixture | What the test checks |
| --- | --- |
| [macOS Tahoe 26.1](test/fixtures/macos-tahoe.ips) | Select the triggered worker when a translated process omits `faultingThread`. |
| [iOS 26.1](test/fixtures/ios-26.ips) | Recognize the FrontBoard watchdog code `0x8badf00d` without a text description. |

The [browser app](src/app.js) and [command-line analyzer](scripts/analyze-folder.js) share the [parser](src/crashParser.js). The [local server](scripts/server.js) serves the app and records aggregate counts.

## Deployment

The server defaults to `127.0.0.1:4173`. Set `HOST` and `PORT` to change the listener. Set `CRASHPAD_STATS_PATH` to move aggregate counts from `.data/stats.json`.

```sh
HOST=0.0.0.0 PORT=8080 npm start
```

The [Dockerfile](Dockerfile) uses these container settings. See the [Sprite deployment guide](docs/DEPLOYMENT.md) for the public instance.

## Apple crash report references

- [Diagnosing issues using crash reports and device logs](https://developer.apple.com/documentation/xcode/diagnosing-issues-using-crash-reports-and-device-logs)
- [Analyzing a crash report](https://developer.apple.com/documentation/xcode/analyzing-a-crash-report)
- [Examining the fields in a crash report](https://developer.apple.com/documentation/xcode/examining-the-fields-in-a-crash-report)
- [Interpreting the JSON format of a crash report](https://developer.apple.com/documentation/xcode/interpreting-the-json-format-of-a-crash-report)
- [Identifying the cause of common crashes](https://developer.apple.com/documentation/xcode/identifying-the-cause-of-common-crashes)

## Accessibility and Translation

The UI targets WCAG 2.2 AA checks for the main analyzer, privacy page, and stats page. Keep interactive controls keyboard reachable, preserve visible `:focus-visible` styling, and run an axe scan when changing layouts or generated report markup.

Static and dynamic UI strings live in `src/i18n/en.js`. The `src/i18n/dom.js` module applies translations to HTML with `data-i18n*` attributes. Report rendering calls `t()` directly. To add a locale, copy the English catalog, translate values only, and load it from the same module.

## License

MIT. See [LICENSE](LICENSE).
