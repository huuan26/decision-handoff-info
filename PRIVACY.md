# Decision Handoff data notice

Decision Handoff is a Forge app for Confluence and Jira. This notice describes the contest version of the app.

## Data used

When a page editor explicitly publishes a handoff, the app stores the Confluence page ID, title, version and link; the selected Jira issue IDs, keys and summaries; the decision, change, reason and required action entered by the editor; the editor's Atlassian account ID; and publication timestamps. It stores each issue's handoff status, status history and actor account IDs. If an assignee asks for clarification, it stores the question, answer and related timestamps and account IDs.

The app reads current Jira assignees and permissions, and Confluence page access, when displaying or changing handoffs. Its read-only Rovo actions use the asking user's identity to check access before returning handoff information. The app does not store Rovo chat prompts or responses.

## Storage and sharing

These records are stored in Atlassian Forge app storage, scoped to the app installation. The app has no external data server and does not send handoff records to a third-party service. Users who can view the relevant Confluence page and Jira issue can see the associated handoff through the app. A page publisher can answer clarification; the current Jira assignee can change their issue's handoff status.

The contest version does not provide an in-app deletion control or a fixed retention period. Site administrators can contact the maintainer about installation data. Do not post private page content, account IDs or secrets in a public support issue.

## Contact

For questions about this app, use the [public support issues](https://github.com/huuan26/decision-handoff-info/issues).
