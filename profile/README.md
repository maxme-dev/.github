<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/maxme-dev/.github/main/profile/images/logo-dark.svg">
    <img src="https://raw.githubusercontent.com/maxme-dev/.github/main/profile/images/logo-light.svg" width="280" alt="MAXME">
  </picture>
</h1>

**You see and approve what changes Claude and your projects.**

Two free plugins for [Claude Code](https://code.claude.com/docs). Use one or both.
Both are early versions.

| | [**MAXME Keep**](https://github.com/maxme-dev/maxme-keep) | [**MAXME Watch**](https://github.com/maxme-dev/maxme-watch) |
|---|---|---|
| In one line | Keeps the rules you approve, and stops risky commands | Tells you what changed around you, before it surprises you |
| Use it when | You keep telling Claude the same things | You use plugins, MCP servers, AI models or packages that others update |
| What you approve | Each rule, unless you let it add them | Plugin updates and fixes |

## Why MAXME

Two things change how Claude Code works for you. One comes from you: what you tell it
while you work, which is easily lost. The other comes from outside: a plugin update, a
reworded tool, an AI model with a shutdown date, often without you noticing.

MAXME puts both in front of you, so that you decide. MAXME Keep looks after what comes
from your own work. MAXME Watch looks after what comes from outside.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/maxme-dev/.github/main/profile/images/maxme-overview-dark.svg">
  <img src="https://raw.githubusercontent.com/maxme-dev/.github/main/profile/images/maxme-overview-light.svg" width="500" alt="How MAXME works. What you tell Claude goes to MAXME Keep, which suggests a rule. Updates and changes from outside go to MAXME Watch, which reports them. Both come to you, and you decide. Rules, plugin updates and fixes go in after your yes. MAXME Keep also has a safety gate that stops risky commands before they run.">
</picture>

Two limits to know: Watch can hold a plugin update only when auto-update is off for its
marketplace, and it reports a changed remote tool or a retiring model but can't stop it.

## Install

In Claude Code, add the marketplace once:

```text
/plugin marketplace add maxme-dev/maxme
```

Then install what you want and restart Claude Code:

| Plugin | Install | First step |
|---|---|---|
| MAXME Keep | `/plugin install maxme@maxme` | [Turn it on in a project](https://github.com/maxme-dev/maxme-keep#get-started) |
| MAXME Watch | `/plugin install maxme-watch@maxme` | Run `/maxme-watch:check` |

MAXME Keep's install name is just `maxme`.

## Your data

Neither plugin has an account or tracking, and there is no MAXME server. Watch looks
things up online, such as package versions; its
[README](https://github.com/maxme-dev/maxme-watch#what-leaves-your-computer) lists
what it sends. MAXME Keep's is [here](https://github.com/maxme-dev/maxme-keep#your-data).

## Licence

Both plugins are free to use, also at work, but you can't sell them. The code is public
under the Sustainable Use License: see
[MAXME Keep's](https://github.com/maxme-dev/maxme-keep/blob/main/LICENSE) and
[MAXME Watch's](https://github.com/maxme-dev/maxme-watch/blob/main/LICENSE).
