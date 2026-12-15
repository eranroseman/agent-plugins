# agent-plugins

One repository states the skills a machine should have on Claude Code and
Codex, delivers them as plugins each agent CLI installs with its own commands,
and watches the upstreams it takes skills from.

## Why

A skill reaches an agent from an upstream that moves, through an agent CLI
that installs plugins its own way. Done by hand that is a pin per upstream, a
copy per change, and two install procedures to keep in step, on every machine.
This repository states the set once: the skills it writes or changes ship in
one plugin, the skills it takes as they are come from subset entries that pin
part of an upstream at one commit or, for superpowers and
`writing-clearly-and-concisely`, from their upstreams' own marketplaces,
unpinned, and a daily watch says when an upstream has moved past a pin. Every
pin is written once, in the marketplace manifest or in `vendored.json`, and a
test holds every copy to its upstream.

## What it ships

Marketplace entries in `.claude-plugin/marketplace.json`, the one file both
agent CLIs read. On Claude Code, installing `software-dev` brings `mattpocock`
as a dependency and `oss` is installed by name; on Codex, each is installed by
name.

- `software-dev`: the plugin this repository writes or changes.
  - `setup-matt-pocock-skills`: a fork of mattpocock/skills' repository
    scaffolder, first-party since the fork. It writes the `## Agent skills`
    block to `AGENTS.md` and leaves `CLAUDE.md` as a one-line `@AGENTS.md`
    import, asks which git convention the repo uses, and carries that
    convention, the design ladder and the task-reports rule. User-invocable
    only.
  - `consistency-audit` and its agent `consistency-audit-inspector`: a
    first-party audit, user-invocable only, that reads a repository whole for
    contradictions, duplication, drifted terms and stale claims, and refutes
    every candidate before reporting it. On Codex, where a plugin cannot ship
    a subagent, it runs as one reader and says so.
  - `diagnosing-bugs`: a copy of mattpocock/skills' reproduction-first
    debugging loop at the `mattpocock` entry's pin, with one declared change,
    a description that scopes it to a bug that resists reproduction or a
    performance regression, where `superpowers:systematic-debugging` covers
    any bug. Model-invoked.
  - `finding-duplicate-functions`: a rewritten fork of obra/superpowers-lab's
    skill, for Python; the plugin LICENSE records what changed.
  - `rethink-audit`: a first-party clean-slate redesign audit of a module,
    service or feature; design only, applying no changes. Held for a redesign.
  - `adhd`: parallel divergent ideation under five isolated cognitive frames,
    scored, clustered and deepened, about ten agent calls. A copy of
    UditAkhourii/adhd at the pin `vendored.json` records, with two declared
    changes, the invocation gate in its frontmatter and the Codex policy file,
    so it is user-invocable only on both agent CLIs: `/adhd <problem>` on
    Claude Code, `$software-dev:adhd <problem>` on Codex.
- `mattpocock`: mattpocock/skills' grilling, research, wayfinder and their
  siblings at a release tag, a subset entry: `grilling`, `handoff`, `teach`,
  `to-questionnaire`, `wait-what`, `writing-for-agents`, `research`,
  `wayfinder`, `wizard`, `codebase-design`, `domain-modeling`,
  `grill-with-docs`, `improve-codebase-architecture`, `prototype`, `retro`
  and `triage`. The skills read `mattpocock:<name>` on both agent CLIs.
- `oss`: scdenney/open-science-skills' `research-wayfinder` at a release tag,
  a subset entry: an interview in rounds that takes a research idea to a
  question, a question to a design, or a design to its reviewer objections,
  or a decision map worked across sessions. The entry carries upstream's
  plugin name, so the skill reads `oss:research-wayfinder` on both agent
  CLIs, and a hand-off to it reaches it: `/oss:research-wayfinder` on Claude
  Code, `$oss:research-wayfinder` on Codex. On Codex the entry delivers
  upstream's Claude version of the skill, not upstream's Codex copy, since a
  git-subdir entry has one path for both agent CLIs; the Claude version's
  frontmatter names Claude Code's tools. Upstream's marketplace ships only the
  whole library, every skill's description loaded into each session, where
  this one skill is wanted. It names upstream's other skills as next steps,
  `hypothesis-building` and `pre-registration-writing` among them, and the
  `thesis:*` skills for a thesis rubric; the entry delivers none of them.
  Licensed CC BY-NC 4.0, which bars commercial use; see License below.

Two plugins come from their upstreams' own marketplaces, not from this one:
obra's superpowers and softaworks' `writing-clearly-and-concisely`. The
blocks below install each on both agent CLIs; nothing in this repository
pins, copies or watches either, and each moves with its upstream (superpowers
with obra's releases, `writing-clearly-and-concisely` with softaworks' main).
A machine that already has either from another marketplace would get a
second copy beside it, every skill twice; install from one.

The same holds for `oss`. A machine with upstream's own
`oss@open-science-skills` keeps both plugins enabled under the one `oss:`
prefix, on Claude Code and on Codex, which installs it from upstream's Claude
marketplace file, and `oss:research-wayfinder` loads twice. Removing
upstream's plugin removes every other skill of its library with it; to keep
those, keep upstream's plugin and skip `oss@eranroseman`, since upstream's
plugin delivers `oss:research-wayfinder` too. To take this entry instead,
remove upstream's plugin with `claude plugin uninstall oss@open-science-skills`
on Claude Code and `codex plugin remove oss@open-science-skills` on Codex.
Where nothing else is wanted from upstream's marketplace, remove it too, so
it no longer offers the duplicate:
`claude plugin marketplace remove open-science-skills` and
`codex plugin marketplace remove open-science-skills`. None of these lines is
in an install block, since an uninstall exits 1 where the plugin is absent.
Upstream's own Codex route is a script that links each skill bare under
`~/.agents/skills`, where a `research-wayfinder` link loads beside
`oss:research-wayfinder`; remove that one link if it points into an
open-science-skills clone. The other links name skills this marketplace does
not deliver.

Every skill a subset entry delivers is upstream's as written; a copy is made
only where this repository changes something, and the change is declared in
the upstream test. A fork is first-party and held to nothing.

## What it depends on

`software-dev` depends on `mattpocock`, so one install on Claude Code brings
both. It uses `writing-clearly-and-concisely:writing-clearly-and-concisely`
for `consistency-audit`'s report, which the install blocks bring from
softaworks' marketplace, and `mattpocock:grilling` and
`mattpocock:domain-modeling`. `consistency-audit` and `rethink-audit` hand
off to `superpowers:writing-plans`, and `rethink-audit` sends requirements
still open to `superpowers:brainstorming`; the install blocks bring
superpowers from obra's marketplace. Nothing here depends on `oss`, so it is
installed by name on both agent CLIs. Each subset entry is pinned at one
upstream commit, and the watch reports when the upstream moves.

## Install

Claude Code:

```sh install-claude
claude plugin marketplace add eranroseman/agent-plugins
claude plugin install software-dev@eranroseman
claude plugin install oss@eranroseman
claude plugin marketplace add obra/superpowers-marketplace
claude plugin install superpowers@superpowers-marketplace
claude plugin marketplace add softaworks/agent-toolkit
claude plugin install writing-clearly-and-concisely@agent-toolkit
```

The second command brings what `software-dev` depends on with it, at user
scope by default, and the third installs `oss`.
The next two commands install obra's superpowers from obra's own marketplace,
the route obra's README gives beside the official one; it brings upstream's
own SessionStart hook. The last two install softaworks'
`writing-clearly-and-concisely` from softaworks' own marketplace,
`agent-toolkit`. The plugin has no version of its own, so Claude Code shows
the marketplace commit as its version.

Codex, which has no dependency concept, so each plugin is added by name:

```sh install-codex
codex plugin marketplace add eranroseman/agent-plugins && for p in software-dev mattpocock oss; do codex plugin add "$p@eranroseman"; done
codex plugin marketplace add obra/superpowers && codex plugin add superpowers@superpowers-dev
codex plugin marketplace add softaworks/agent-toolkit && codex plugin add writing-clearly-and-concisely@agent-toolkit
```

The second line adds obra's repository as a marketplace, which serves one
named `superpowers-dev`, and installs superpowers from it. The third line does
the same on Codex, which reads softaworks' Claude marketplace file.

Codex takes the `owner/repo` shorthand, and neither agent CLI needs a login
for any command here.

## Update

Claude Code, one update per plugin, since a parent's update leaves its
dependencies at their old versions:

```sh update-claude
claude plugin marketplace update eranroseman
claude plugin update software-dev@eranroseman
claude plugin install software-dev@eranroseman
claude plugin update mattpocock@eranroseman
claude plugin install oss@eranroseman
claude plugin update oss@eranroseman
claude plugin marketplace update superpowers-marketplace
claude plugin update superpowers@superpowers-marketplace
claude plugin marketplace update agent-toolkit
claude plugin update writing-clearly-and-concisely@agent-toolkit
```

The `install` after `software-dev`'s update installs any dependency the new
release adds; on an installed plugin whose dependencies are present it
changes nothing. `claude plugin list` names a missing dependency and the
install command for it. The `install` before `oss`'s update installs it on a
machine that predates the entry, where an update alone fails; on a machine
that has it, it changes nothing. Claude Code loads new versions at the next
launch or after `/reload-plugins`.

The last four lines refresh obra's and softaworks' marketplaces and update
their plugins.

Codex:

```sh update-codex
codex plugin marketplace upgrade eranroseman
codex plugin add oss@eranroseman
codex plugin marketplace upgrade superpowers-dev
codex plugin marketplace upgrade agent-toolkit
```

Each `upgrade` re-clones its marketplace when its source moved and
reinstalls every installed plugin from the new commit. Never run `codex plugin
marketplace add` again for an update: on a marketplace already added it
reports it as such, exits 0 and refreshes nothing. A plugin the marketplace
gains later needs its own `codex plugin add`: the second line adds `oss`, and
exits 0 on a machine that has it already; the cleanup below adds
`mattpocock`.

## One-time cleanup

For a machine the retired script `bin/setup` converged before this release.
Run it once, before the update blocks:

```sh cleanup
claude plugin marketplace update eranroseman
claude plugin update software-dev@eranroseman
claude plugin install software-dev@eranroseman
claude plugin uninstall sensemaking@eranroseman
claude plugin uninstall superpowers@eranroseman
claude plugin uninstall writing-clearly-and-concisely@eranroseman
claude plugin marketplace add obra/superpowers-marketplace
claude plugin install superpowers@superpowers-marketplace
claude plugin marketplace add softaworks/agent-toolkit
claude plugin install writing-clearly-and-concisely@agent-toolkit
npx --yes skills remove codebase-design domain-modeling grill-with-docs grilling handoff improve-codebase-architecture prototype research resolving-merge-conflicts teach to-questionnaire triage wait-what wayfinder wizard working-with-claude-code writing-for-agents -g -y
find ~/.agents/skills -maxdepth 1 -type l -lname "$HOME/.local/share/software-dev/*" -delete
rm -rf ~/.local/share/software-dev
ls -d ~/.agents/skills/*.aside.* 2>/dev/null || true
codex plugin marketplace upgrade eranroseman
codex plugin remove sensemaking@eranroseman
codex plugin add mattpocock@eranroseman
codex plugin marketplace add obra/superpowers && codex plugin add superpowers@superpowers-dev
codex plugin marketplace add softaworks/agent-toolkit && codex plugin add writing-clearly-and-concisely@agent-toolkit
```

- The first three lines move `software-dev` to this release, which installs
  any dependency it adds.
- The uninstalls remove from Claude Code the plugins whose entries left the
  marketplace: `sensemaking`, whose two skills ship in `software-dev` now;
  `superpowers@eranroseman`, since superpowers now comes from obra's
  marketplace, which the next two lines install it from; and
  `writing-clearly-and-concisely@eranroseman`, whose skill now comes from
  softaworks' own marketplace, which the two lines after obra's install it
  from. On Codex no line removes `superpowers` or
  `writing-clearly-and-concisely`: both reached a converged machine through
  the script's links, which the `find` and `rm` remove, never as plugins.
- The skills.sh `remove` takes the seventeen skills the script installed that
  the `mattpocock` entry now brings or this release drops;
  `resolving-merge-conflicts` is named because the old install had it, though
  upstream has since removed it. `archify` and `developing-claude-code-plugins`
  stay installed and become your own, as does any other skills.sh install
  (`npx skills list -g` shows them; the same `remove` takes any you no longer
  want). The line needs `npx`, as the install it undoes did.
- The `find` removes the script's symlinks into its clones, and the `rm` the
  clones.
- The `ls` lists what the script moved aside inside the skill root, where
  Codex loads each as a bare skill; review each by hand, since it may be
  yours.
- The Codex `upgrade` is the update block's own first line, so the add after
  it finds the new entry; then `sensemaking` is removed there, `mattpocock` is
  added, and the last two lines add obra's superpowers and softaworks'
  `writing-clearly-and-concisely`, as the install block does.
- Without the cleanup, both agent CLIs load each mattpocock skill twice, bare
  beside `mattpocock:<name>`; Codex lists twice each superpowers skill the
  script linked; and Claude Code keeps `sensemaking`,
  `superpowers@eranroseman` and `writing-clearly-and-concisely@eranroseman`
  installed beside their successors, so their skills load twice.

A repository scaffolded before this release keeps its glossary as
`CONTEXT.md`, which upstream's `domain-modeling` no longer reads: it writes
`GLOSSARY.md` and would start a second glossary beside the old file. In each
such repository, run `git mv CONTEXT.md GLOSSARY.md`; in a multi-context one,
rename each `CONTEXT.md` to `GLOSSARY.md` and `CONTEXT-MAP.md` to
`GLOSSARY-MAP.md`. Then change those names wherever the repository's
`docs/agents/domain.md` and the Domain docs section of its `AGENTS.md` name
them, or re-run `/setup-matt-pocock-skills` there
(`$software-dev:setup-matt-pocock-skills` on Codex).

## Notes

- `archify` is not shipped. [tt-a1i/archify](https://github.com/tt-a1i/archify)
  gives its own install instructions; this repository neither pins nor
  watches it.
- `developing-claude-code-plugins` is not shipped either. Each agent CLI's own
  documentation is current: [Claude Code's documentation map](https://code.claude.com/docs/en/claude_code_docs_map.md)
  and [Codex's plugin build page](https://developers.openai.com/plugins/build/plugins).
  Anyone who wants the skill can install obra's own,
  `superpowers-developing-for-claude-code@superpowers-marketplace` from
  `obra/superpowers-marketplace`, on either agent CLI, which brings
  `working-with-claude-code` with it; this repository neither pins nor
  watches it.
- Claude Code's auto-update is off by default for a third-party marketplace.
  Turning it on is your choice, made once in `/plugin` under Marketplaces:
  select `eranroseman` and turn auto-update on. With it on, Claude Code
  refreshes the marketplace and updates installed plugins after a session
  starts, then prompts for `/reload-plugins` or loads the new version at the
  next launch. The marketplace pins each subset entry at a fixed commit, so
  auto-update delivers this repository's releases and never an upstream's
  HEAD.

## Checks

`tests/run.sh` runs every `tests/test-*.sh`. It needs `bash` 4.4 or later,
`jq` and `git`, and refuses with the list otherwise. It also refuses, naming
them, while any files are neither tracked nor ignored, since the checks take
their file lists from git while the tests run over the working tree. Some
checks need a tool this machine may lack: each such check is skipped with a
line naming the tool, and the run ends by summing what it did not verify.
The versions those checks are held to are declared in `tests/tools.txt`; the
three npm tools install with `npm install -g <tool>@<version>`, the three
binaries from their release pages. The Codex manifest check needs `python3`
with `pyyaml` and fetches Codex's validator from GitHub at a pinned commit,
as the upstream test fetches each pin; offline, they fail rather than skip.

Every run that is not refused writes `tests/results.tsv`, one row per check
under a header naming the commit; a report cites that file rather than
pasting output.
`scripts/format` rewrites what the format checks check. CI runs
`tests/run.sh` with `--no-skip`, so nothing is skipped there, uploads the
result file as an artifact, and, in a second job that also runs daily,
installs the plugin and its entries through the install blocks above on the
newest stable release of each agent CLI and asserts that each loads the
skills it declares, and checks every `superpowers:` and
`writing-clearly-and-concisely:` reference in the shipped skills against the
plugins it installed.

## Layout

```text
scripts/           what CI, the maintainer and a plan's controller run: the upstream watch, the formatter, and the plan gates docs/agents/plans.md names
plugins/           the one plugin, software-dev
vendored.json      one record per upstream repository copied or forked from, with its copies and forks
.claude-plugin/    the marketplace manifest both agent CLIs read: the plugins and the subset entries, with their pins
.github/           the CI workflows, and dependabot.yml, which moves their action pins
.claude/workflows/ the saved Workflow scripts a plan's controller runs, which docs/agents/plans.md names
tests/             every check; tests/run.sh runs them, tests/install-check.sh is the install job's, and tests/tools.txt pins the tools
docs/agents/       the conventions the agents read: issue tracker, triage labels, domain docs, plans
docs/Professional-Editorial-Standards-2024.md   the editorial reference
docs/superpowers/  historical artifacts: specs and plans, each read as of its commit
GLOSSARY.md        the vocabulary: contested terms with their retired forms, and the leading words
AGENTS.md          the agents' instruction file; CLAUDE.md imports it
CODING_STANDARDS.md  the rules a review applies that no check holds
SECURITY.md        how to report a vulnerability privately
```

## License

MIT. See `LICENSE`. Each upstream this repository copies or forks from is
credited in the plugin's own LICENSE. A subset entry copies nothing: each
agent CLI fetches its skills from the upstream at the pin, under the
upstream's license. The `oss` entry's is CC BY-NC 4.0, which bars commercial
use, and the entry's `license` field records it.
