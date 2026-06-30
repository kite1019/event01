---
name: auto-notification
description: Use when the user asks to create, configure, review, or operate automatic notifications, reminders, alerts, status updates, or escalation messages. Guides agents to choose triggers, channels, content, cadence, privacy safeguards, and verification steps before sending or implementing notifications.
disable-model-invocation: false
---

# Auto Notification

## Overview

Create or operate automatic notifications in a way that is timely, useful, and safe. A notification should have a clear trigger, audience, channel, message, cadence, and stop condition. It should avoid leaking secrets, private user data, internal-only details, or noisy implementation logs.

## When to Use

Use this skill when the task involves any of the following:

- Automatic status updates for long-running work.
- Reminders, alerts, or scheduled notifications.
- CI/CD, deployment, monitoring, or incident notifications.
- Product, order, event, form, account, or system activity notifications.
- Escalation messages when failures, thresholds, or security signals are detected.
- Reviewing an existing notification flow for privacy, security, or reliability issues.

## Required Inputs

Before implementing or sending notifications, identify:

1. **Trigger**: What event starts the notification?
2. **Recipient**: Who should receive it?
3. **Channel**: Where should it be sent? Examples: email, Slack, LINE, SMS, push, webhook, issue comment, PR comment.
4. **Message**: What should the recipient know or do?
5. **Cadence**: Should it be instant, batched, scheduled, retried, or throttled?
6. **Stop condition**: When should notifications stop?
7. **Severity**: Is it informational, warning, urgent, or security-sensitive?
8. **Auditability**: Should sends be logged, and if so, what minimal metadata is safe to keep?

If any required input is missing and the correct default is not obvious from the repository or user request, ask a concise clarification before sending external notifications or making irreversible changes.

## Workflow

1. **Classify the notification**
   - Informational: progress, completion, summary.
   - Action required: review, approval, manual intervention.
   - Failure: job failure, delivery failure, threshold breach.
   - Security-sensitive: auth, secrets, permissions, payment, personal data, suspicious activity.

2. **Confirm the audience**
   - Send only to recipients who need the information.
   - Prefer roles or configured owners over hard-coded personal addresses.
   - Avoid broad channels for sensitive events.

3. **Minimize the message**
   - Include the event, current state, impact, next action, and a safe link if available.
   - Do not include secrets, tokens, passwords, session IDs, full payloads, private customer data, or raw logs.
   - For security-sensitive events, include enough context to investigate without exposing exploit details unnecessarily.

4. **Control noise**
   - Deduplicate repeated events.
   - Add rate limits for recurring failures.
   - Batch low-priority updates when appropriate.
   - Include a clear resolution or stop condition.

5. **Make delivery resilient**
   - Use retries with backoff for transient failures.
   - Record safe delivery metadata, such as timestamp, event type, recipient group, channel, and status.
   - Do not log message bodies if they may contain sensitive data.

6. **Verify behavior**
   - Test the trigger path.
   - Test failure handling.
   - Test opt-out, unsubscribe, or suppression rules when applicable.
   - Confirm the notification does not expose sensitive data.

## Message Template

Use this compact structure unless the target channel has an established template:

```text
[Severity] Short event title

What happened:
- <brief event summary>

Impact:
- <who or what is affected>

Action:
- <recommended next step>

Reference:
- <safe link or identifier, if available>
```

## Security and Privacy Rules

- Never include API keys, tokens, passwords, private keys, cookies, authorization headers, or session identifiers.
- Never include full request or response payloads unless they are explicitly sanitized.
- Mask personal data by default. Prefer partial identifiers, such as the last 4 characters of an ID.
- Do not send customer data to third-party channels unless the repository already has an approved pattern for that channel.
- Do not expose internal infrastructure details unless the recipient needs them.
- Treat webhook URLs and notification provider credentials as secrets.
- Store secrets only in the repository's approved secret manager or CI secret store.
- If a notification may cross a trust boundary, explicitly review the data included in the message.

## Implementation Checklist

- [ ] Trigger is specific and testable.
- [ ] Recipients are scoped to the minimum necessary audience.
- [ ] Channel is appropriate for severity and sensitivity.
- [ ] Message is concise and sanitized.
- [ ] Retries, throttling, and deduplication are considered.
- [ ] Delivery failures are handled safely.
- [ ] Logs avoid sensitive message content.
- [ ] Tests or manual verification cover success and failure paths.
- [ ] Documentation explains how to change recipients, channels, and thresholds.

## Do Not

- Do not send external notifications without clear user authorization.
- Do not hard-code credentials, private webhook URLs, phone numbers, or personal email addresses.
- Do not create noisy loops that repeatedly notify on the same unresolved event.
- Do not reveal unredacted logs, stack traces with secrets, or customer data.
- Do not make notification delivery block critical application flows unless the product explicitly requires it.
