# Daily business recommendations with n8n

**Related case study** · [Four-agent executive assistant](./case-studies/executive-assistant.md)

This example turns a daily operations snapshot into an HTML report for a manager. It combines a Python notebook, an n8n webhook, GPT-4o, Gmail, Google Sheets and Slack.

[Open the notebook](./AI_Daily_Business_Recommendation_Agent.ipynb) · [Download the workflow](./My%20workflow.json) · [Read the original engineering notes](./README%20%281%29.md)

## What's in the repository

| File | Purpose |
| --- | --- |
| [AI_Daily_Business_Recommendation_Agent.ipynb](./AI_Daily_Business_Recommendation_Agent.ipynb) | Notebook with the operations data example. |
| [My workflow.json](./My%20workflow.json) | The n8n export to import. It starts with a webhook, so scheduling is handled separately. |
| [README (1).md](./README%20%281%29.md) | Background, design notes and report formatting. Use the filenames on this page for the current export. |

## Walk through a test report

1. Review the notebook's webhook target and prepare a sample dataset with no client information.
2. Import the JSON into n8n. Choose test credentials for the model, Gmail, Sheets and Slack. Set an inbox, spreadsheet and channel you control before executing the workflow.
3. Start the test webhook and send one sample snapshot. Inspect the generated recommendations against the source figures.
4. Check that the email is readable, the sheet contains the expected summary and Slack receives one notification. Check for an existing message before retrying after a failed run.

The sample does not include a standalone SQL deployment package. Verify recommendations with the underlying data before making business decisions.

---

**[Abdullah Feroz](https://github.com/i250036-creator)** · [Portfolio](https://abdullah-feroz.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/abdullah-feroz-465126379/) · [Upwork](https://www.upwork.com/freelancers/~01df000fe1bec0fc1f)
