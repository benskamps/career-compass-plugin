# Where this plugin comes from

Built from [v2.17.2 in career-compass-mcp](https://github.com/benskamps/career-compass-mcp/tree/fe578076d5a712a373fb68332b37257515944c54).

- The plugin is skills only: `skills/`, the icon, the manifest, LICENSE.txt and a privacy
  policy for this version. There is no MCP server, no `.mcp.json`, and no program that runs on your
  computer.
- Each skill file is `plugin/skills/` at that commit with two things removed: the
  `allowed-tools` lists (they name the full version's MCP tools), and the passages marked
  full-only, which tell Claude to read the full version's saved files on your computer.
- `plugin.json` is `plugin/.claude-plugin/plugin.json` at that commit, with the listing
  fields in `plugin/directory.json` laid over it and the repository set to this one.
- 19 files in the plugin in total.

The full Career Compass plugin, which adds a local server that remembers your career
history and tracks your applications, is a separate plugin for Claude Code. The
career-compass-mcp README says how to install it.

The build script is
[scripts/build-plugin-skills.mjs](https://github.com/benskamps/career-compass-mcp/blob/main/scripts/build-plugin-skills.mjs)
in career-compass-mcp, so each release can be regenerated and compared.
