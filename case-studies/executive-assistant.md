# Four-agent executive assistant for a founder

**n8n · GPT-4o · Gmail · Notion · Web search**

A founder can finish a meeting with a clear decision and still lose the follow-up in an inbox. I built four focused automations to carry the work from email to meeting preparation, meeting notes and a reminder.

[Original Upwork portfolio entry](https://www.upwork.com/freelancers/~01df000fe1bec0fc1f?p=2077563026657320960) · [Separate daily reporting example](../README.md)

## Four parts of a working day

| Task | What I built | What the founder can use |
| --- | --- | --- |
| Triage email | Process incoming Gmail messages with GPT-4o | A shorter list of messages to review |
| Prepare for a call | Gather background through web search | Context for the next conversation |
| Capture a meeting | Summarize meeting notes in Notion | A record of what was discussed |
| Track a project | Check follow-ups on a 24-hour interval | A reminder to revisit open work |

## Example handoff

This walkthrough uses invented data.

1. An email from Northwind Studio requests a revised proposal before Thursday. The founder flags it for the next call.
2. Before the call, the research brief gives the founder background on the company.
3. After the call, the meeting summary records that Sam will send the updated proposal.
4. The project tracker brings the open item back for review after 24 hours.

## How I would check a new installation

- Send the same test email twice and inspect the resulting action list for duplicates.
- Give the summarizer notes without an owner. The result should flag the gap instead of assigning someone.
- Mark a task complete before the reminder window and confirm that no stale alert goes out.
- Review the sources in a research brief before using claims in an external email.

This case study describes a separate portfolio build. The original n8n export, mailbox data and meeting notes are excluded. The checks above are proposed acceptance tests for a future implementation.
