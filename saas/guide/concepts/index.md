---
title: Concepts
sidebar_position: 1
---

AuditHub helps users manage [projects](/saas/guide/concepts/projects). Each project definition contains the metadata that AuditHub requires to facilitate usage of its security tools.
For each project, the user creates a [version](/saas/guide/concepts/versions), uploading a snapshot of the project's source code.
Then the user can start a [task](/saas/guide/concepts/tasks) using one of the offered security [tools](/saas/guide/concepts/tools), to either statically or dynamically analyze the specific version of this project, and produce [findings](/saas/guide/concepts/findings).
Each finding is a potential security vulnerability, that the user can manage and either characterize as a true positive, or opt to ignore.

AuditHub organizes projects inside [organizations](/saas/guide/concepts/organizations). Users are granted access to an organization, and can work with the projects within. A user may have access to multiple organizations, but can only have one of them active at any time.

<!-- AUDITING-FEATURES: start -->

Moreover, for security companies, AuditHub is a comprehensive audit facilitation platform. Besides the offered security tools, AuditHub allows users to collaborate while reviewing the source code of a project, and define and manage security [issues](/saas/guide/concepts/issues). These issues are reported by the auditors to the project's developers from within AuditHub, which allows the two parties to further collaborate on addressing these issues. Collaboration is captured in [threads](/saas/guide/concepts/threads), which keep the audit discussion and decisions in one place. The final list of issues is attached to the audit report.
<!-- AUDITING-FEATURES: end -->

Organizations share a balance of [credits](/saas/guide/concepts/credits) for tool and AI usage. [Seats](/saas/guide/concepts/seats) determine how many users can join an organization. For plan options and billing operations, see [Subscription Plans, Add-ons, and Billing](/saas/guide/subscription_plans_and_billing).
