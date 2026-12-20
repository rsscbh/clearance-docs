# Clearance user guide

Clearance answers "Can we ship this?" for a Jira version or sprint. It gives a 0-100 readiness score and a verdict, shows the issues, pull requests, builds and deployments behind every reason, and lists the fewest fixes that get you to GO.

## Before you start

- **Jira Cloud with Rovo.** The Clearance agent lives in Rovo chat. The release cockpit page works without Rovo.
- **An organization admin to install.** Clearance reads Teamwork Graph, and apps with Teamwork Graph permissions need an org admin to approve them.
- **Connected dev tools (recommended).** Connect GitHub (GitHub for Atlassian) or another dev tool to Jira, and put issue keys such as `PAY-4` in branch names, commits and PR titles. Clearance reads pull requests, builds and deployments from Teamwork Graph first. When Teamwork Graph returns nothing for them, Clearance reads the same facts from Jira's development information instead (see [Where dev data comes from](#where-dev-data-comes-from)). Without any dev data, Clearance still scores the Jira signals and tells you which signals it skipped.
- **Confluence (optional).** To publish release notes as a Confluence page, Clearance must also be installed in Confluence on the site. Without it, Clearance gives you the notes to paste.

## Ask the agent

Open Rovo chat, choose **Agents**, search for **Clearance**, and ask:

| Ask | What you get |
| --- | --- |
| Can we ship PAY 2.3? | Verdict, score, reasons with links, and the path to GO |
| Which risky changes in this release have no tests? | Bug fixes, high-priority work and large PRs with no green build, test issue or "tested" label |
| What do we fix first to reach GO? | The shortest fix list, with owners and the score after each fix |
| Turn the path to GO into Jira tasks | One task per step, assigned and linked, after you confirm |
| Draft the release notes for this version | Notes grouped into features, fixes, improvements and known issues; publish to Confluence after you confirm |
| How would this score have done on our past releases? | A backtest over recent released versions |
| Check your data sources for PAY-4 | Which data Clearance can read on your site, and why a signal might be skipped |

You can name a version as "2.3", "PAY-2.3" or by id, or ask about a sprint ("the current sprint in PAY").

Clearance never creates or changes anything without asking first.

## The release cockpit

In a Jira project, open **Release readiness** in the sidebar (under Apps). Pick a version or sprint to see:

- **The verdict and score**, with a confidence figure (the share of the score's weight that could be checked) and the trend since the first snapshot.
- **Every signal** with the points it lost and the issues behind it.
- **The path to GO**: the fewest fixes, in order, with the owner and the score after each one.
- **Evidence**: one row per issue with its status, owner, pull request, build, the environment it is **Deployed** to, and its test evidence. The line above the table says where the dev data came from, for example "PRs, deployments and builds from Jira".
- **Track record**: the same score replayed on your past released versions, each marked **Caught** (low score, and the release later needed a hotfix or had bugs reported against it), **Clean**, **False alarm** or **Missed**.
- **Check data sources**: a button that shows what Clearance can read on your site.

## How the score works

The score is computed by fixed rules, not by AI. The same data always gives the same score; the agent only explains it.

| Signal | Weight | Blocks GO on its own |
| --- | --- | --- |
| Open blocker bugs | 20 | yes |
| Failing builds (latest run per pipeline) | 15 | yes |
| Risky but untested changes | 20 | no |
| Done without a merged PR | 10 | no |
| Unreviewed PRs | 10 | no |
| Not deployed to staging yet | 10 | no |
| Late scope changes (added in the last 72 hours) | 5 | no |
| Release notes missing or stale | 5 | no |
| Unowned work | 5 | no |

Signals with no data, for example no builds connected, are skipped rather than counted against you, and the score is scaled over the signals that ran. The confidence figure shows how much of the weight was checked. 80 or more is GO, 60 to 79 is GO WITH RISKS, and anything lower, or any hard blocker, is NO-GO.

- **Risky** means a bug fix, high-priority work, a large PR (500+ lines or 20+ files) or a change that touches more than one repo. Test evidence is a green build, a linked test issue, or a label such as `tested` or `qa-passed`.
- **Staging** means any pre-production environment: `staging`, `stage`, `preprod`, `pre-production`, `uat` or `testing`.
- **Late scope changes** count issues added in the last 72 hours, so this penalty goes away on its own as the release settles.

### Where dev data comes from

Clearance asks Teamwork Graph for each issue's pull requests, builds and deployments. If Teamwork Graph links them but returns no details, or returns nothing at all, Clearance reads Jira's development information for the same issues instead:

- **Pull requests:** whether each issue has an open or a merged PR. A closed PR counts as merged here.
- **Builds:** whether the latest build is failing.
- **Deployments:** which pre-production environments the issue reached.

Jira does not say whether a PR was reviewed, so **Unreviewed PRs** is skipped when PRs come from Jira, and the confidence figure drops to match.

### Track record (backtest)

The track record replays the score as it would have been on each past release date, using Jira's issue history. Builds, PRs, deployments and release notes cannot be rebuilt for past dates, so the backtest scores the Jira signals only: blockers, risky untested work, late scope changes and unowned work. A release counts as bad if a bug was reported against it within 30 days or a patch version (for example 1.9.1 after 1.9) followed within 14 days.

## Use Clearance from Claude Code, Cursor and other MCP clients (preview)

> **Preview.** Atlassian's MCP support for Forge apps is in preview. On some sites, clients connect and sign in but can't load the tools. If that happens, use the Clearance agent in Rovo chat or the release cockpit, which give the same answers.

A site admin can let MCP clients call Clearance's read-only tools: Atlassian Administration > Apps > Sites > your site > Connected apps > Clearance > turn on the tools. Then add the server, for example in Claude Code:

```
claude mcp add --transport http clearance https://mcp.atlassian.com/forge/<app id>
```

Run `/mcp`, sign in, and ask "Is PAY-2.3 safe to deploy?". Every call runs as you, with your Jira permissions.

## Troubleshooting

- **"No PRs or builds" for a release:** ask "Check your data sources for <issue key>" with an issue that has a linked PR, or press **Check data sources** in the cockpit. It tells you whether Teamwork Graph answered, what it found, and what Jira's development information says about the same issue.
- **"Teamwork Graph is throttling" or a sudden drop in score:** Teamwork Graph limits requests for a few minutes after heavy use. Wait a minute or two and check again.
- **The agent isn't Clearance:** Rovo chat opens on the default agent. Pick Clearance under Agents.
- **Publishing fails:** Clearance needs to be installed in Confluence, and you need permission to create pages in the space.

## Privacy

Clearance runs on Atlassian's platform, stores no personal data and sends nothing outside Atlassian. See the [privacy policy](privacy-policy.md).

## Support

See [support](support.md).
