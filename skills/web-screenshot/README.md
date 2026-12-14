# Web Screenshot

Capture real web application screenshots using Chromium and Chrome DevTools MCP.

## Overview

The Web Screenshot skill enables OpenCode to interact with web applications through Chromium, capture screenshots, validate responsive layouts and generate visual documentation.

Unlike image generation tools, this skill captures the actual rendered application.

## Features

- Full-page screenshots.
- Desktop, laptop, tablet and mobile viewports.
- Individual component screenshots.
- Authenticated application navigation.
- Before and after visual comparisons.
- Automated visual documentation.
- Screenshot validation.

## Requirements

- OpenCode
- Chromium or Google Chrome
- Node.js and npm
- Chrome DevTools MCP

## Installation

Follow the [installation guide](../../docs/installation.md) and install the `web-screenshot` skill.

Configure Chrome DevTools MCP using the configuration provided in [examples/opencode.json](examples/opencode.json).

## Usage

Start OpenCode from your application directory and ask:

> Use the web-screenshot skill to capture the dashboard at http://localhost:3000 in desktop and mobile viewports.

## Viewport profiles

| Profile | Resolution |
|---|---|
| Desktop | 1920 × 1080 |
| Laptop | 1366 × 768 |
| Tablet | 768 × 1024 |
| Mobile | 390 × 844 |

## Output

Screenshots are stored in `docs/screenshots/` by default.

When multiple views are captured, the skill can generate a Markdown report containing screenshots, viewport information and capture status.

## Examples

See [example prompts](examples/prompts.md).

## Security considerations

The skill interacts with real browser sessions and application content.

Use authorized test accounts, avoid capturing sensitive information and review screenshots before publishing them.

## Limitations

- Requires a working Chrome DevTools MCP server.
- Authentication may require user interaction.
- Visual comparison capabilities depend on the agent model.
- Browser behavior may vary across Chromium versions.

## Version

1.0.0

## License

Apache License 2.0. See the repository [LICENSE](../../LICENSE).
