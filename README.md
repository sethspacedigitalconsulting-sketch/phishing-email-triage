# Phishing Email Triage: Simulated Mailbox Alert

## Objective

Practice identifying phishing indicators and documenting a safe response without opening a link or attachment.

## Scenario

This is a simulated email. The `.example` domains and `198.51.100.77` address are reserved documentation placeholders. No real link or attachment was provided.

```text
From: "Microsoft 365 Support" <notice@ms-365-security.example>
Reply-To: <helpdesk@account-verify.example>
To: employee@company.example
Subject: URGENT: Mailbox access suspended in 30 minutes

Authentication-Results: SPF=fail; DKIM=none; DMARC=fail
Received: from mailer.ms-365-security.example [198.51.100.77]
Attachment: Mailbox_Restore.html

Your mailbox will be disabled in 30 minutes.
To restore access, sign in immediately:

[Review mailbox now]
Actual link: https://ms-365-security.example/restore
