# Privacy Policy — Jira Triage Agent

Effective date: 12 December 2026

Jira Triage Agent ("the app") is developed by Lux-Agent (Rizqi Akbar Pratama). Contact: risyxieee123@gmail.com.

## What the app does

The app helps triage Jira issues: it reads issue details, classifies priority, searches for possible duplicate issues, suggests an assignee based on past resolved work, and drafts a triage report as a Jira comment (only after the user confirms in chat).

## Data the app accesses

To do this, the app reads Jira data on the site where it is installed: issue summaries, descriptions, status, priority, labels, assignee and reporter names, comments, and project information. It accesses this data through Atlassian's Forge platform using the permissions granted at install time (`read:jira-work`, `read:jira-user`, `write:jira-work`, `storage:app`).

## Data the app stores

When a triage report is posted, the app saves a triage record in Atlassian Forge storage (hosted by Atlassian, on the same site): the triage report text, the priority name, the suggested assignee's display name, duplicate issue keys, the Jira comment ID, the issue key, and the time it was saved. The record is overwritten when the same issue is triaged again. The app does not store Atlassian account IDs, passwords, or payment data.

## What the app does not do

- It does not sell, share, or send your data to any third party.
- It does not send Jira data outside Atlassian's platform.
- It does not track users across sites.

## Retention and deletion

Triage records are kept until overwritten by a newer triage of the same issue, or until the app is uninstalled from the site (which removes its Forge storage). To request deletion of stored triage data, contact risyxieee123@gmail.com.

## Changes

If this policy changes, the date above will be updated.
