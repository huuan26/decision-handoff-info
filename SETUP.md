# Install and try Decision Handoff

Decision Handoff is a Forge app for **Confluence Cloud and Jira Cloud**. The Codegeist submission contains the installation link. You need site administrator access to install an app. Use a site with both products; the Confluence action and Jira panel share one app installation.

1. Open the installation link in the Codegeist submission. Select your Atlassian site and install the app for **Confluence and Jira**. Approve the displayed read and app-storage scopes.
2. Create a Confluence page describing a decision change. For example, write that API clients must move from `/v1/orders` to `/v2/orders` and explain what changed.
3. Create two Jira issues for the affected work and assign them to a test user. Keep their issue keys.
4. On the Confluence page, open **More actions (•••) → Apps → Decision Handoff**. Enter the decision, change, reason, required action and the issue keys. Select **Preview issues**, verify the titles and assignees, then select **Publish handoff**.
5. Open each Jira issue and expand the **Decision Handoff** panel. The current assignee can acknowledge, request clarification or mark the work updated after acknowledging. The publisher can answer a clarification from the Confluence action.
6. Ask the **Decision Handoff** Rovo agent what decision affects the open issue or what remains for the source page. Its answers should cite the page and issue links. Rovo availability depends on the site's Atlassian plan and permissions.

Editing the Confluence page alone does not publish a handoff. The Jira issue's own workflow status does not change the handoff state.

For help, [open a support issue](https://github.com/huuan26/decision-handoff-info/issues) without including private content or secrets. See the [data notice](PRIVACY.md).
