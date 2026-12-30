<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/maxme-dev/.github/main/profile/images/logo-dark.svg">
    <img src="https://raw.githubusercontent.com/maxme-dev/.github/main/profile/images/logo-light.svg" width="280" alt="MAXME">
  </picture>
</h1>

**You see and approve what changes Claude and your projects.**

Two free plugins for [Claude Code](https://code.claude.com/docs). Use one or both.

| | [**MaxKeep**](https://github.com/maxme-dev/maxkeep) | [**MaxWatch**](https://github.com/maxme-dev/maxwatch) |
|---|---|---|
| In one line | Keeps the rules you approve, and stops risky commands | Tells you what changed around you, and what needs a look in your projects |
| Use it when | You keep telling Claude the same things | You use plugins, MCP servers, AI models or packages that others update, or want to know about exposed keys and known vulnerabilities |
| What you approve | Each rule, unless you let it add them | Plugin updates and fixes |

## Why MAXME

Two things change how Claude Code works for you. One comes from you: what you tell it
while you work, which is easily lost. The other comes from outside: a plugin update, a
reworded tool, an AI model with a shutdown date, often without you noticing.

MAXME puts both in front of you, so that you decide. MaxKeep looks after what comes
from your own work. MaxWatch looks after what comes from outside.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/maxme-dev/.github/main/profile/images/maxme-overview-dark.svg">
  <img src="https://raw.githubusercontent.com/maxme-dev/.github/main/profile/images/maxme-overview-light.svg" width="500" alt="How MAXME works. What you tell Claude goes to MaxKeep, which suggests a rule. Updates and changes from outside go to MaxWatch, which reports them. Both come to you, and you decide. Rules, plugin updates and fixes go in after your yes. MaxKeep also has a safety gate that stops risky commands before they run.">
</picture>

MaxWatch holds a plugin update when auto-update is off for its marketplace. A changed
remote tool or a retiring model it reports, so that you can act on it. In the projects
you add, it also looks for known vulnerabilities, keys left in the code and open database
rules, and can prepare some fixes as a pull request that you merge.

## Install

In Claude Code, add the marketplace once:

```text
/plugin marketplace add maxme-dev/maxme
```

Then install what you want and restart Claude Code:

| Plugin | Install | First step |
|---|---|---|
| MaxKeep | `/plugin install maxkeep@maxme` | [Turn it on in a project](https://github.com/maxme-dev/maxkeep#get-started) |
| MaxWatch | `/plugin install maxwatch@maxme` | Claude offers a first check, or type `/maxwatch:check` |

Installed before as MAXME Keep or MAXME Watch? In Claude Code, type
`/plugin marketplace update maxme`, then `/reload-plugins`. The commands then start with
`/maxkeep:` and `/maxwatch:`.

## Your data

Neither plugin has an account or tracking, and there is no MAXME server. MaxWatch looks
things up online, such as package versions; its
[README](https://github.com/maxme-dev/maxwatch#what-leaves-your-computer) lists
what it sends. MaxKeep's is [here](https://github.com/maxme-dev/maxkeep#your-data).

## Licence

Both plugins are free to use, also at work, but you can't sell them. The code is public
under the Sustainable Use License: see
[MaxKeep's](https://github.com/maxme-dev/maxkeep/blob/main/LICENSE) and
[MaxWatch's](https://github.com/maxme-dev/maxwatch/blob/main/LICENSE).
