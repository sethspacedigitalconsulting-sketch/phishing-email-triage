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
Triage findings
Indicator	Assessment
Sender domain	The message claims to be Microsoft 365 Support but uses a different domain.
Reply-To	Replies would go to a different domain from the displayed sender.
Email authentication	The supplied simulation reports SPF failure, no DKIM, and DMARC failure. These results were not independently verified.
Urgency	The 30-minute deadline pressures the recipient to act quickly.
Link destination	The actual link uses a non-Microsoft-looking domain. I did not open it.
HTML attachment	Unexpected HTML could display a fake sign-in page or redirect. The file was not provided or analyzed; its extension alone does not prove malware.


Verdict
Phishing   high confidence within this simulation. The combined sender, Reply-To, authentication, urgency, link, and attachment clues support this assessment.
Recommended response
- Do not reply, open the attachment, or follow the link.
- Report the message through the organization’s phishing-reporting process.
- Quarantine the message and preserve the original email and headers for investigation.
Scope and limitations
This was a static review of a simulated message. No real sender, domain, authentication result, link, or attachment was investigated. The exercise does not confirm that malware was present.
References
- RFC 2606: Reserved example domains
- RFC 5737: Documentation-only IPv4 addresses
- Microsoft Support: Report phishing email
