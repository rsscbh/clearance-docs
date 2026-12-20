# Clearance privacy policy

_Last updated: December 2026_

This policy covers **Clearance: Release Go/No-Go for Jira** ("Clearance"), an app for Atlassian cloud products published by Clearance ("we"), its Atlassian Marketplace partner.

## Summary

Clearance runs entirely on Atlassian's Forge platform. It has no servers of its own, sends no data outside Atlassian, uses no analytics or tracking, and we, the publisher, cannot see your data.

## What Clearance reads

When someone on your site asks Clearance about a release, it reads, as that person and only with their permissions:

- Jira issues, versions, sprints and their history;
- pull requests, commits, builds and deployments linked to those issues, from Atlassian's Teamwork Graph, or from Jira's development information when Teamwork Graph has none;
- Confluence pages that look like release notes for the version.

## What Clearance stores

In Forge hosted storage on your site, which Atlassian operates and which follows your site's data residency:

- score thresholds you set for a project;
- one score snapshot per version per day (score, verdict and the names of the signals that lost points);
- the keys and titles of follow-up tasks Clearance created for a release.

Clearance does not store names, email addresses, account ids or any other personal data.

## What Clearance writes

Only after a user confirms in the chat: Jira follow-up tasks and a Confluence release notes page.

## Sharing

We do not sell, share or transfer any data. Nothing is sent to us or to third parties. If a site admin turns on MCP access, an MCP client that a user signs in to (for example Claude Code) can call Clearance's read-only tools as that user. That connection is controlled by your admin and by Atlassian.

## Logs

Forge keeps short-lived logs on Atlassian's platform for troubleshooting. Error messages in them can include Jira issue keys. They do not leave Atlassian.

## Retention and deletion

Data stays in Forge storage while Clearance is installed. When you uninstall Clearance, Atlassian deletes its storage under its Forge data retention rules.

## Security

Clearance only calls Atlassian APIs through Forge, always as the signed-in user. It has no external network access, no shared secrets and no API tokens. Report a security issue to the contact below; we aim to reply within two business days.

## Contact

Questions or requests: [clearance.support@gmail.com](mailto:clearance.support@gmail.com)
