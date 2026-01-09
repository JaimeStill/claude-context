# Project Roadmap

## Current Status

The claude-context repository provides:
- Documentation explaining hierarchical context architecture
- Templates for creating skills, plugins, and CLAUDE.md files
- Go development skills (go-core, go-library, go-api, go-testing, go-containers, imagemagick)
- Example configurations for user and project levels

Skills are currently installed via direct symlinks to `~/.claude/skills/`.

## Future Work

### Marketplace and Plugin Registration

Investigate and implement proper plugin distribution:

1. **Local Marketplace Creation**
   - Create a local marketplace structure for personal/team plugins
   - Register marketplace in `~/.claude/plugins/known_marketplaces.json`
   - Enable `/plugin install` workflow for local plugins

2. **Plugin Registration**
   - Understand how `installed_plugins.json` integrates with Claude Code
   - Determine if manual registration is supported or if marketplace is required
   - Document the correct plugin installation flow

3. **Distribution Options**
   - GitHub-based marketplace for public sharing
   - Local filesystem marketplace for personal use
   - Direct plugin installation without marketplace

### References
- Official marketplace: `~/.claude/plugins/marketplaces/claude-plugins-official/`
- Marketplace schema: `https://anthropic.com/claude-code/marketplace.schema.json`
