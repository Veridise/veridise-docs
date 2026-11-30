---
title: Tools
sidebar_position: 5
---

AuditHub provides security `tools` that run against a [project version](/saas/guide/concepts/versions). Each tool supports a specific type of analysis and can produce [findings](/saas/guide/concepts/findings). In short, AuditHub offers:

- **a fuzzer for DeFi**: [OrCa](/orca)
- **static analyzers for DeFi**: [DeFi Vanguard](/vanguard)
- **static analyzers for ZK**: [ZK Vanguard](/zkvanguard)
- **formal verifiers for ZK**: [Picus](/picus-v2)
- **an AI-powered security reviewer**: Scout analyzes code to identify potential vulnerabilities and can use AuditHub’s security tools to support its analysis.

Tools are executed through [tasks](/saas/guide/concepts/tasks), which capture the execution context and configuration for a specific version. Auditors and developers use these tools to automate security analysis during a review.

For launching and reviewing tool runs, see [Security Tools and Tasks](/saas/guide/pages/projects/project_viewer/task_summary).
