# Clearance user guide

Clearance answers "Can we ship this?" for a Jira version or sprint. It gives a 0-100 readiness score and a verdict, shows the issues, pull requests, builds and deployments behind every reason, and lists the fewest fixes that get you to GO.

## Before you start

- **Jira Cloud with Rovo.** The Clearance agent lives in Rovo chat. The release cockpit page works without Rovo.
- **An organization admin to install.** Clearance reads Teamwork Graph, and apps with Teamwork Graph permissions need an org admin to approve them.
- **Connected dev tools (recommended).** Connect GitHub (GitHub for Atlassian) or another dev tool to Jira, and put issue keys such as `PAY-4` in branch names, commits and PR titles. Without dev data, Clearance still scores the Jira signals and tells you which signals it skipped.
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

In a Jira project, open **Release readiness** in the sidebar (under Apps). Pick a version or sprint to see the score, its trend, every signal with its evidence, the path to GO and the track record from past releases.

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

Signals with no data, for example no builds connected, are skipped rather than counted against you, and the score is scaled over the signals that ran. 80 or more is GO, 60 to 79 is GO WITH RISKS, and anything lower, or any hard blocker, is NO-GO.

## Use Clearance from Claude Code, Cursor and other MCP clients

A site admin can let MCP clients call Clearance's read-only tools: Atlassian Administration > Apps > Sites > your site > Connected apps > Clearance > turn on the tools. Then add the server, for example in Claude Code:

```
claude mcp add --transport http clearance https://mcp.atlassian.com/forge/<app id>
```

Run `/mcp`, sign in, and ask "Is PAY-2.3 safe to deploy?". Every call runs as you, with your Jira permissions.

## Troubleshooting

- **"No PRs or builds" for a release:** ask "Check your data sources for <issue key>" with an issue that has a linked PR. It tells you whether Teamwork Graph answered and what it found.
- **The agent isn't Clearance:** Rovo chat opens on the default agent. Pick Clearance under Agents.
- **Publishing fails:** Clearance needs to be installed in Confluence, and you need permission to create pages in the space.

## Privacy

Clearance runs on Atlassian's platform, stores no personal data and sends nothing outside Atlassian. See the [privacy policy](privacy-policy.md).

## Support

See [support](support.md).
