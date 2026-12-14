# OpenCode Skills

![License](https://img.shields.io/github/license/magicdrums/opencode-skills)
![Stars](https://img.shields.io/github/stars/magicdrums/opencode-skills)
![Last commit](https://img.shields.io/github/last-commit/magicdrums/opencode-skills)
![OpenCode](https://img.shields.io/badge/OpenCode-Skills-blue)

[English](README.md) | [Español](README.es.md)

## Overview

An open-source collection of reusable skills for OpenCode, focused on development, automation, DevOps, testing, and documentation.

This project aims to extend AI coding agents with specialized, reusable and well-documented capabilities.

## Available Skills

| Skill | Description | Category | Version |
|---|---|---|---|
| [web-screenshot](skills/web-screenshot/) | Capture real web application screenshots using Chromium and Chrome DevTools MCP. | Browser Automation | 1.0.0 |

## Quick Start

Clone the repository:

```bash
git clone https://github.com/magicdrums/opencode-skills.git
cd opencode-skills
```

Install a skill globally:

```bash
mkdir -p "${XDG_CONFIG_HOME:-$HOME/.config}/opencode/skills"
cp -rn skills/web-screenshot "${XDG_CONFIG_HOME:-$HOME/.config}/opencode/skills/"
```

Each skill may have additional dependencies. Read its documentation before using it.

## Documentation

- [Installation Guide](docs/installation.md)
- [Web Screenshot Skill](skills/web-screenshot/README.md)
- [Contributing](CONTRIBUTING.md)
- [Changelog](CHANGELOG.md)

## Project Goals

- Provide reusable and independent agent skills.
- Promote open-source tools and standards.
- Simplify development and infrastructure automation.
- Provide clear documentation and practical examples.
- Encourage community contributions.

## Contributing

Contributions, bug reports, feature requests and new skills are welcome.

Please read the [contribution guidelines](CONTRIBUTING.md) before submitting a pull request.

## License

This project is licensed under the Apache License 2.0.

See [LICENSE](LICENSE) for details.

## Maintainer

[magicdrums](https://github.com/magicdrums)

This is an independent community project and is not officially affiliated with OpenCode.
