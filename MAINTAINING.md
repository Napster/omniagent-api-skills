# Maintaining this repo

This guide is for the people who maintain the Napster API skills and the Claude plugin. For installing and using them, see the [README](README.md).

## How changes reach users

The repo root is the plugin (`"source": "./"` in `.claude-plugin/marketplace.json`), and `main` is what ships. Two groups get changes differently:

- **`npx skills add` and fresh plugin installs** get whatever is on `main` at install time.
- **Existing Claude Code plugin installs** stay on the copy they installed until the plugin's `version` changes. Claude Code caches each plugin under its version string, so new commits don't reach these users until the version changes.

So every merge to `main` that changes what the plugin ships (skills, commands, assets, MCP config, manifest) needs a version bump. Without one, new and existing installs end up with different content under the same version number.

## Versioning

The version lives in `.claude-plugin/plugin.json` only. Don't add `version` to the entry in `.claude-plugin/marketplace.json`: when both are set, Claude Code uses the `plugin.json` value without warning.

The plugin follows [semantic versioning](https://semver.org). The version describes the plugin itself, not the Napster API, Web SDK, or Edge MCP, which each have their own versions.

| Bump | When | Example |
|---|---|---|
| **Major** | A change that breaks something users rely on: a skill or command is renamed or removed, the plugin is renamed, the bundled MCP server is renamed or replaced, or the skills move to a new major version of something they teach (such as Web SDK 2 → 3) | `1.4.2` → `2.0.0` |
| **Minor** | A platform release: new or updated guidance for the API, Web SDK, or Edge MCP, including new skills | `1.4.2` → `1.5.0` |
| **Patch** | A correction between releases: a wrong field, a broken example, clearer wording | `1.4.2` → `1.4.3` |

When a release also includes a breaking change, a major bump replaces the minor one.

## Release workflow

1. Branch from `main` as `skills/<release>-sync` and make the release's skill changes there.
2. Bump the version in `.claude-plugin/plugin.json` in the same pull request.
3. In the PR description, note which platform release the new version covers.
4. Merge on release day, not before. Fresh installs pick up `main` right away, so an early merge teaches features the API doesn't have yet.

A fix between releases gets its own pull request with a patch bump. It can merge any time.

## Adding, renaming, or removing a skill

- A skill is a folder under `skills/` with a `SKILL.md`. The folder name and the `name` in the frontmatter must match.
- The frontmatter `description` decides when an agent picks the skill. Name the phrases a developer would say and what the skill produces.
- Keep each `description` at 1,024 characters or fewer, the Agent Skills spec limit. Claude Desktop and claude.ai reject the plugin upload if any skill goes over it. `claude plugin validate` doesn't check the length.
- Update the README: the skill list under **What's inside** and the skill count (it appears more than once).
- Renaming or removing a skill, or renaming `commands/omniagent-quickstart.md`, is a major bump. Adding a skill is a minor bump.

## MCP configuration

The docs MCP server is configured in `.mcp.json` (the plugin) and `.cursor/mcp.json` (Cursor). Keep the server name (`napster-docs`) and URL the same in both.

## Before you merge

Validate the manifests:

```bash
claude plugin validate .
```

It doesn't check description length, so check any description you changed against the 1,024-character limit.

Try the plugin from your working tree:

```bash
claude --plugin-dir .
```

## After a version bump merges

Check that an existing install picks up the new version:

```bash
claude plugin marketplace update napster
claude plugin update napster-omniagent-api@napster
```

The second command should report the new version. If it says the plugin is already at the latest version, the bump didn't reach `main`.
