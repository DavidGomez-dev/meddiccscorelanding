---
permalink: /security/
title: "Security Policy"
---

# Security Policy

**Last updated: December 14, 2026**

At Meddicc Score, we take the security of our users' data very seriously. This Security Policy outlines the measures we take to protect your information and ensure the integrity and confidentiality of your data.

## Connecting an MCP client

Supported AI assistants, agent platforms and other Model Context Protocol (MCP) clients connect to Meddicc Score over HTTPS using OAuth. The sign-in flow checks the client and callback address and uses PKCE to bind the authorization code to the requesting client. Enter verification and pairing codes on the Meddicc Score authorization page. Keep them out of chats and support messages.

**Personal workspace.** Email verification connects you to your personal workspace. A one-time review processes the supplied notes without creating a saved deal. When you enable private history, you can ask the assistant to save and read revisions. Access checks scope those revisions to the authorized workspace.

**HubSpot account.** An administrator must authorize account linking. The connector can read deals across that account. It does not apply the individual seller’s HubSpot record visibility. Check the portal, deal and requested action on the approval page before starting, recalculating or refilling a qualification. These operations can save changes. A refill respects locked answers.

**Ending access.** Disconnect Meddicc Score in your assistant settings. For help revoking a connection, contact support with the assistant name and, for HubSpot, the portal ID. You can request deletion of saved reviews separately. [Support](mailto:support@meddiccscore.com)

## CRM integrations

The embedded HubSpot application uses HubSpot authentication. The separate assistant connector requires its own consent before it can access a linked CRM account.

## Database storage and backups

Our primary production database is hosted in Frankfurt, Germany. Database backups have a seven-day retention period. See the [deletion instructions](/privacy/#data-retention-and-deletion) for personal workspaces and HubSpot-linked accounts.

## Incident Response

### What Happens in Case of a Breach

In the unlikely event of a data breach, we will promptly notify you and the relevant authorities as required by applicable law. We will take all necessary steps to mitigate the impact of the breach and prevent any further unauthorized access to your data. Our incident response plan includes:

- Immediate investigation of the breach to determine its scope and impact.
- Notification to affected users and relevant authorities within the legally required timeframe.
- Measures to contain and mitigate the breach, including securing affected systems and data.
- Steps to prevent future breaches, including reviewing and updating our security practices and controls.

## Monitoring and Logging

For connector tool calls we record the account, user identifier, assistant, tool name, time, result status, duration and reported model token counts when available. Tool-call audit entries omit the submitted notes and response content and expire after 90 days. Private reviews saved at a seller’s request are stored separately. [Privacy policy](/privacy/)

## Third-Party Service Providers

We use several third-party service providers (sub-processors) to perform services on our behalf. Our [Privacy Policy](/privacy/#service-providers-and-the-data-they-handle) explains what each provider category handles and how to request provider details. We ensure that all third-party service providers adhere to strict security standards to protect your data.

## User Responsibilities

### Protecting Your Account

While we take extensive measures to protect your data, you also play a crucial role in maintaining the security of your account. We recommend that you:

- Use a strong, unique password for your account and change it regularly.
- Enable two-factor authentication (2FA) if available.
- Be cautious of phishing attempts and do not share your login credentials with anyone.
- Log out of your account when using shared or public devices.

## Contact Us

For any questions or concerns regarding your security, you may contact us using the following details:

- Email: {{ site.email }}

## Updates to This Security Policy

We may update this Security Policy from time to time to reflect changes in our practices or legal requirements. We will notify you of any significant changes by updating the "Last updated" date at the top of this policy and, where appropriate, by other means.

---

**Note:** This Security Policy is part of our commitment to transparency and accountability in how we handle your data. We encourage you to review this policy regularly to stay informed about our security practices.
