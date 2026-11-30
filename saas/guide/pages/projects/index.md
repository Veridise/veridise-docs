---
title: Projects
---

# Projects

The **Projects** page is the home page of AuditHub. It displays all projects created within an organization.

:::info
For background on projects and versions, see [Projects](/saas/guide/concepts/projects) and [Versions](/saas/guide/concepts/versions). This page focuses on how to navigate and manage the projects.
More information on project creation can be found in the [Create Project](/saas/guide/pages/projects/create_project) section.
:::

You can view the **Projects** page in two modes: grid view and table view. In table view, you can also sort projects by name, active status, and creation date. Additionally, a search bar is available to filter projects by name.

![image](../../../screenshots/projects_grid_view.png)
![image](../../../screenshots/projects_table_view.png)

You can also star projects to mark them as favorites. Starred projects will appear in the **Favorite Projects** section in the left sidebar, allowing you to access them quickly and conveniently.

![image](../../../screenshots/projects_page_favourite_projects.png)

Each project card includes a set of available actions, accessible from the dropdown menu by clicking the three dots in the corner of the card:

- **Edit project**: allows you to modify the project’s configuration

- **Show details**: displays the current configuration of the project

- **Delete project**: permanently deletes the project

![image](../../../screenshots/project_actions_grid_view.png)
![image](../../../screenshots/project_actions_table_view.png)

On the **Projects** page, you can also set organization notification preferences by clicking the bell button in the top-left corner. This opens a menu with all available notification options. By default, all notifications are enabled.

![image](../../../screenshots/projects_page_notifications.png)

## Project statistics

From the **Projects** page, you can open project statistics for any project by clicking the statistics button on the project card.

![image](../../../screenshots/projects_page_project_statistics.png)

This opens the project statistics view, where you can inspect project-related activity, conversations, and resource usage. The view is organized into seven tabs: **Overview**, **Context Docs**, **Conversations**, **Findings**, **Issues**, **Consumption**, and **Subscriptions and Credits**.

### Overview

The **Overview** tab summarizes the current state of the project. It shows high-level metrics such as the number of raised issues, open conversations, and fix review progress. Below these metrics, the page displays breakdowns for issues, findings, task runs, triaging statuses, and available project versions.

You can use this tab to review issue distribution by status, severity, and type, as well as finding severity and task run status. The **Versions** section lists all uploaded versions and includes controls for searching and filtering versions. The **Recent Tasks** section lists the latest tool runs across all versions, together with their status, findings count, and creation time. The tasks can be opened directly from the table.

You can also perform common project actions directly from this tab. Use [**Add version**](/saas/guide/pages/projects/project_viewer/project_configuration_and_version_management#create-new-version) to upload a new project version, [**Launch Task**](/saas/guide/pages/projects/project_viewer/task_summary#tasks) to start a new task, and **Refresh** to load the latest available data.
![image](../../../screenshots/project_statistics_overview_1.png)
![image](../../../screenshots/project_statistics_overview_2.png)

### Context Docs

The **Context Docs** tab lets you maintain project-level Markdown documents that provide context for Scout's AI-assisted reviews. Use them to describe the project's architecture, assumptions, invariants, security rules, or review guidance.

To create a document:

1. Click **New document**, or **Create first document** if none exist.
2. Enter a filename with a `.md` or `.markdown` extension, such as `architecture.md`.
3. Write the document's content in Markdown. Use **Preview** to check its formatting.
4. Click **Create document**.

Use the search field to find documents and select a document from the list to view its content.

![image](../../../screenshots/project_statistics_context_docs_1.png)
![image](../../../screenshots/project_statistics_context_docs_2.png)

### Conversations

The **Conversations** tab provides a project-level view of all conversation threads associated with the project, including code threads and issue threads. The summary area shows the total number of threads, the number of open and resolved threads, and the number of threads matching the current filters.

You can search conversations by title, file, or finding, and filter them by type, status, and version. The sort control allows you to change the order in which threads are displayed. Conversation groups can be expanded to inspect individual threads, and selecting a thread opens its details and comments on the right side of the page.

![image](../../../screenshots/project_statistics_conversations_1.png)

You can reply to a thread directly from this view. However, existing messages cannot be edited or deleted here. To manage an existing message, open the original thread using the **Go to thread** link.

![image](../../../screenshots/project_statistics_conversations_2.png)

![image](../../../screenshots/project_statistics_conversations_3.png)

### Findings

The **Findings** tab brings together the findings from the project's tool runs. Summary cards show the total number of findings, the number with critical or high severity, how many need review, and how many have been triaged.

Use the search field and filter controls to narrow the list. Select a finding to open its description and details in the side panel.

You can update a finding's triage status directly from the table or details panel. Use **History** to review finding actions, or the discussion button to open the selected finding's conversation. For background on automated results and triage, see [Findings](/saas/guide/concepts/findings).

![image](../../../screenshots/project_findings.png)

### Issues

The `Issues` tab provides a dedicated view of all project issues. At the top of the page, you can find general statistics, including the total number of issues, how many are critical or high priority, and their distribution across open and resolved statuses. Moreover, the [issue management actions](/saas/guide/pages/projects/project_viewer/audit_issue_management#issues) available in the **Project Viewer** can also be performed here.

![image](../../../screenshots/project_statistics_issues.png)

### Consumption

The **Consumption** tab shows the credits used by this project's tasks, grouped by subscription period or extra credit purchase. The **Available now** balance reflects credits shared across the organization, while the consumption and task details shown here relate to the current project.

The **Current credit sources** table lists each source's validity period, allocated credits, consumed credits, remaining balance, and status. Expand a source to see the project tasks funded by it, including the tool, completion date, total task credits, and credits drawn from that source. Task totals include a breakdown of compute and AI usage.

A task can draw credits from more than one source, so **From this source** may be lower than the task's total consumption. For more information about credits in AuditHub, see [Credits](/saas/guide/concepts/credits).

![image](../../../screenshots/project_consumption.png)

### Subscriptions and Credits {#subscription-and-credits}

The **Subscriptions and Credits** tab displays the organization's subscription and extra credit purchases. Each subscription appears once, alongside individual extra credit purchases. The table shows the purchase date, validity end date, credit allowance, and status. The current plan is also shown in the page header. Available plan actions are described in the [billing guide](/saas/guide/subscription_plans_and_billing#where-to-manage-your-subscription).

For information about plans, add-ons, and billing, see [Subscription Plans, Add-ons, and Billing](/saas/guide/subscription_plans_and_billing).

![image](../../../screenshots/project_subscriptions_and_credits.png)
