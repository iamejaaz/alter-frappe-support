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
- **Summarize** and **Diagnose** on helpdesk tickets, at `support.frappe.io` and at the helpdesk site you saved on that page.
- **Find a fix** on GitHub issues.

A button opens Alter beside the page and starts a normal chat with the skills of this plugin. Go on by typing: ask a question, ask for a reply to the customer, or ask to prepare a fix.

- The chat asks before each command. It changes nothing on a ticket and sends nothing until you ask for it and allow it.
- The scripts that reproduce a problem use the benches from Settings, also from the panel. To write a fix, choose **Open in Alter** and give the chat the bench folder.
- `fr` and `gh` work in the panel on Claude Code and API connections. On Codex, commands in the panel have no network, so the chat uses the text of the page. Use Codex in the Alter window for the rest.
- You do not need the buttons: type what you want in the panel on any page.

This needs Alter with the browser panel and version 0.4.0 of this plugin. The buttons are described in `panel.json` and `prompts.json` in `skills/frappe-support-diagnosis`.

### Values the scripts read

| Setting | Variable |
|---|---|
| Repro benches: develop, version-16, version-15 | `ALTER_REPRO_DEVELOP`, `ALTER_REPRO_VERSION_16`, `ALTER_REPRO_VERSION_15` |
| MariaDB root password, to make a missing repro site | `MYSQL_ROOT_PASSWORD` |
| Site, API key and API secret, so `fr` does not ask the keychain | `FRAPPE_SITE`, `FRAPPE_API_KEY`, `FRAPPE_API_SECRET` |

### When something does not work

| Message | Fix |
|---|---|
| `can't run fr` | Install frappectl. Alter looks in PATH and the usual program folders |
| `fr` asks for a keychain password, or the run hangs | Fill in the Frappe credentials in Settings, Frappe Support |
| `Profile '<name>' not found in frappectl config.` | Run `fr` once by hand to make the profile, then choose Import from fr again |
| `no bench for '<version>'` | Choose the folder in Settings, Frappe Support, Repro benches |
| No buttons on a ticket | Save the address of your helpdesk under Site, for example `https://support.example.com`. The ticket address must end in `/helpdesk/tickets/<number>` |

## Update and remove

- With Alter: Settings, Plugins, then Update or Remove next to the plugin.
- Without Alter: run the copy steps again to update. To remove, delete `frappe-support-diagnosis` and `frappe-support-reply` from `~/.claude/skills` and `~/.codex/skills`.

## License

MIT. See `LICENSE`.
