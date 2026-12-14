# Installation Guide

## Prerequisites

Install OpenCode by following the official documentation:

https://opencode.ai/docs/

Additional dependencies are documented individually for each skill.

## Clone the repository

```bash
git clone https://github.com/magicdrums/opencode-skills.git
cd opencode-skills
```

## Global installation

Install a skill for all OpenCode projects:

```bash
mkdir -p "${XDG_CONFIG_HOME:-$HOME/.config}/opencode/skills"

cp -rn skills/web-screenshot \
  "${XDG_CONFIG_HOME:-$HOME/.config}/opencode/skills/"
```

## Project installation

Install a skill for a specific project:

```bash
cd /path/to/your/project

mkdir -p .opencode/skills

cp -rn /path/to/opencode-skills/skills/web-screenshot \
  .opencode/skills/
```

## License

Retain the repository LICENSE file and any applicable attribution notices when redistributing skills.

## Chrome DevTools MCP

The web-screenshot skill requires Chrome DevTools MCP.

On Fedora:

```bash
sudo dnf install -y chromium nodejs npm
```

Merge the MCP configuration from `skills/web-screenshot/examples/opencode.json` into your OpenCode configuration.

Verify the Chromium executable path:

```bash
command -v chromium
```

Verify MCP availability:

```bash
opencode mcp list
```

## Verify installation

Start OpenCode and ask:

> Load the web-screenshot skill and describe its available capabilities.

## Update

Pull the latest repository changes:

```bash
git pull --ff-only
```

Review the changes and back up the installed skill before replacing it.

## Uninstall

Remove the installed skill directory after confirming its location.

Uninstalling a skill does not automatically remove its MCP dependencies or browser configuration.

## Troubleshooting

- Verify that SKILL.md exists in the expected skill directory.
- Verify that the skill name matches its directory.
- Check MCP server availability.
- Check Node.js and Chromium versions.
- Review the OpenCode configuration.
- Report unresolved problems through GitHub Issues.
