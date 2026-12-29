# MAXME

**You see and approve what changes Claude and your projects.**

Two free plugins for [Claude Code](https://code.claude.com/docs). Use
one or both. Both are early versions.

| Plugin | What it does |
|---|---|
| [**MAXME Keep**](https://github.com/maxme-dev/maxme) | Finds rules worth keeping in your sessions, asks you, and gives Claude only what you approved. Blocks risky commands before they run |
| [**MAXME Watch**](https://github.com/maxme-dev/maxme-watch) | Reports updates, retiring AI models and known vulnerabilities in your Claude setup and projects. Holds plugin updates until you approve them |

## Install

In Claude Code, add the marketplace once:

```text
/plugin marketplace add maxme-dev/maxme
```

Then install what you want:

```text
/plugin install maxme@maxme
/plugin install maxme-watch@maxme
```

`maxme` is MAXME Keep. Restart Claude Code, then follow the first steps for
[Keep](https://github.com/maxme-dev/maxme#get-started) or
[Watch](https://github.com/maxme-dev/maxme-watch#install).

## Your data

Neither plugin has an account or tracking, and there is no MAXME server. Watch looks
things up online, such as package versions; its
[README](https://github.com/maxme-dev/maxme-watch#what-leaves-your-computer) lists
what it sends. Keep's is [here](https://github.com/maxme-dev/maxme#your-data).

## Licence

Both plugins are free to use, also at work, but you can't sell them. The code is public
under the Sustainable Use License: see [Keep's](https://github.com/maxme-dev/maxme/blob/main/LICENSE)
and [Watch's](https://github.com/maxme-dev/maxme-watch/blob/main/LICENSE).
