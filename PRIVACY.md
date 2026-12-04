# Déjà Vu privacy policy

Last updated: 3 December 2026

Déjà Vu is a free Forge app for Jira and Jira Service Management, built by an independent developer (GitHub: Prahas10). It runs entirely on Atlassian's Forge platform.

## What the app reads
*   Jira issues, issue links, sprints, priorities, the Severity field and issue history on the site where it is installed. It reads these only to decide whether a fix promised in a post-incident review is still open, and whether a new incident looks like an earlier one.
*   Through Atlassian's Teamwork Graph, the pull requests and deployments linked to a promised fix (title, link and status). This is read as the person viewing the issue, so it shows only what that person can already see. Nothing from it is stored.

## What the app stores
*   **Issue properties on Jira issues.** Derived facts (for example "this issue is a promised fix for INC-142" and how many sprints it was carried over), and choices people make in the app (a deferral date with an optional reason, and "not the same" choices). For each deferral the app also stores whether the priority was lowered or the fix was taken out of a sprint, the old and new priority names and the old priority's ID, and why no warning was posted when none was.
*   **A property on the app's own slip warnings.** Which deferral the warning was about and, when a person later undid it (raised the priority back or put the fix back in a sprint), the date and which kind.
*   **Forge storage.** A log of what the app did (issue key, outcome, the app's reason and timing), kept for 7 days. A daily count of AI calls, kept for 2 days. Cached field settings for the site, kept for 1 hour. The keys of the sample issues the app created.

Déjà Vu does not store Atlassian account IDs, names or email addresses.

## What the app writes in Jira
Déjà Vu posts internal comments on incidents and promised fixes. A comment can name the assignee of a promised fix. A slip warning @mentions the person who lowered the fix's priority or moved it out of a sprint. This is information already in Jira, shown back in Jira.

## AI
To write one short sentence about what went wrong last time, the app sends the earlier incident's summary and description to Atlassian-hosted AI models (Forge LLM). @mentions and account IDs are removed first. Nothing is sent to any service outside Atlassian. Each site is limited to 200 AI calls a day. If the AI call fails, the comment is posted with fixed wording instead.

## Where data lives
All data stays in your Atlassian site, Forge storage and Forge LLM. The app makes no calls to servers outside Atlassian.

## Removing data
Uninstalling the app deletes its Forge storage. The issue properties and comments stay on your issues until they are deleted. The app's "Remove sample data" button deletes the sample issues it created.

## Contact
Open an issue at https://github.com/Prahas10/deja-vu-support/issues. Please don't include customer data or anything confidential.
