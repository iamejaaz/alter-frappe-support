# Frappe Support skills for Alter

> [!IMPORTANT]
> **Give this repo link to your coding agent and say: install this plugin.**

This plugin is for people who answer tickets on a Frappe Helpdesk site. It adds two skills, and it turns on the support parts of the Alter desktop app. It also works in Claude Code and in Codex.

## Install (steps for the agent)

Do these steps yourself. The user should not have to do anything by hand.

### With Alter

1. Open Alter, then Settings, then Plugins.
2. Under Available, click Install next to Frappe Support. Or paste `https://github.com/iamejaaz/alter-frappe-support` and click Install.
3. Settings now shows a Frappe Support page. Fill in the helpdesk site and the bench folder for each version there.

Alter copies every folder under `skills/` to `~/.claude/skills/<skill-name>`. There is no install script.

### Without Alter

```sh
git clone --depth 1 https://github.com/iamejaaz/alter-frappe-support /tmp/alter-frappe-support
mkdir -p ~/.claude/skills
for d in /tmp/alter-frappe-support/skills/*/; do
  rm -rf ~/.claude/skills/"$(basename "$d")" && cp -R "$d" ~/.claude/skills/
done
```

For Codex, do the same with `~/.codex/skills`. Then tell the user to start a new chat.

### What the skills need

- The `frappectl` command line (`fr`), signed in to the helpdesk site. The [Frappe plugin](https://github.com/iamejaaz/alter-frappe) has a skill that installs it.
- `git` and the GitHub CLI `gh`, signed in.
- A local bench for each version you want to reproduce on. `skills/frappe-support-diagnosis/scripts/repro-setup.sh` makes them.

Never ask the user to paste a key or a password into the chat. The user signs in to `fr` in their own terminal.

## Skills

| Skill | What it does |
|---|---|
| `frappe-support-diagnosis` | Reads the whole ticket, finds the code, checks which versions are affected, reproduces on a bench when that decides the verdict, and checks for an existing fix. |
| `frappe-support-reply` | Solves the ticket with the skill above, prepares the fix when it is a real bug, then drafts a short plain reply and posts it only after a yes. |

## What it turns on in Alter

- Settings, Frappe Support: the helpdesk site, credentials and the bench folder for each version.
- The Alter browser extension shows its panel on helpdesk tickets (summarize, diagnose, draft a reply, prepare a fix on a local branch) and on GitHub issues (prepare a fix, then push it and open a pull request). The panels are described in `panel.json` and `prompts.json` in `skills/frappe-support-diagnosis`.

## Update and remove

- With Alter: Settings, Plugins, then Update or Remove next to the plugin.
- Without Alter: run the copy steps again to update. To remove, delete `frappe-support-diagnosis` and `frappe-support-reply` from `~/.claude/skills` and `~/.codex/skills`.

## License

MIT. See `LICENSE`.
