# Web Screenshot

[English](README.md) | [Español](README.es.md)

Capture real web application screenshots using Chromium and Chrome DevTools MCP.

## What does this skill do?

This skill enables OpenCode to interact with real web applications through Chromium, capture screenshots, validate responsive layouts and generate visual documentation.

## Features

- Full-page screenshots.
- Responsive viewport captures.
- Individual component screenshots.
- Authenticated application navigation.
- Before and after visual comparisons.
- Markdown screenshot reports.
- Screenshot validation.

## Requirements

- OpenCode.
- Chromium or Google Chrome.
- Node.js and npm.
- Chrome DevTools MCP.

## Installation

Follow the [installation guide](../../docs/installation.md).

Configure Chrome DevTools MCP using the example provided in [examples/opencode.json](examples/opencode.json).

## Usage

Start OpenCode from your application directory and enter:

> Use the web-screenshot skill to capture http://localhost:3000 in desktop and mobile viewports.

## Viewport profiles

| Profile | Width | Height |
|---|---:|---:|
| Desktop | 1920 | 1080 |
| Laptop | 1366 | 768 |
| Tablet | 768 | 1024 |
| Mobile | 390 | 844 |

## Output

By default, screenshots are saved in `docs/screenshots/` within the target project.

The skill can also generate a Markdown report when capturing multiple views.

## Examples

See [example prompts](examples/prompts.md).

## Security

Use authorized browser sessions and test accounts. Review screenshots before sharing them publicly.

## Limitations

- Requires a working Chrome DevTools MCP server.
- Authentication may require user interaction.
- Visual analysis depends on the agent model.
- Full-page image dimensions may differ from viewport dimensions.

## License

Apache License 2.0. See [LICENSE](../../LICENSE).
