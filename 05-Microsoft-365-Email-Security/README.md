Microsoft 365 Email Security – Academic Lab
Project Overview
This project documents learning from a RangeForce academic module on Microsoft 365 email security and incident response. It focuses on how inbox rules and organization-wide transport (mail flow) rules work, how threat actors may abuse them, and how an analyst can review configurations and understand available evidence-collection methods.

Project type: Academic learning and security analysis
Environment: RangeForce learning material; Microsoft 365 / Exchange Online concepts
Hands-on status: Conceptual study and documentation. No live Microsoft 365 tenant investigation or rule collection is claimed.

Objectives
- Explain the difference between individual mailbox inbox rules and organization-wide transport rules.
- Identify examples of legitimate rule use and potentially suspicious behavior.
- Understand PowerShell commands used to retrieve and export existing rules.
- Describe the role of Microsoft-Extractor-Suite in collecting Microsoft 365 investigation data.
- Explain why Unified Audit Log review is important when investigating historical or deleted rule activity.
- Outline a basic investigation and documentation workflow.
Topics Covered
1. Inbox Rules
Inbox rules apply to an individual mailbox. They can organize messages by moving, deleting, marking, or forwarding email based on configured conditions.

Potential warning signs include unexpected external forwarding, rules that delete or move security notifications, and rules that target password-reset messages. These behaviors require investigation and are not automatically proof of compromise.
2. Transport Rules
Transport rules, also called mail flow rules, are centrally managed and apply to messages as they pass through an organization's mail flow.

Legitimate uses include data loss prevention, encryption, disclaimers, and routing. Potential abuse includes adding unauthorized recipients, redirecting sensitive messages, or blocking important communications. Unusual rule names (for example, a single punctuation character) may be worth reviewing but are not proof of malicious activity.
3. Reviewing and Exporting Inbox Rules
The learning material introduced Exchange Online PowerShell commands:
Install-Module -Name ExchangeOnlineManagement
Connect-ExchangeOnline
Get-InboxRule -Mailbox user@user.com | Export-Csv -NoTypeInformation InboxRules.csv
Get-InboxRule retrieves existing rules for the specified mailbox. Export-Csv saves the returned information in CSV format. Appropriate permissions are required.
4. Microsoft-Extractor-Suite
The module introduced Microsoft-Extractor-Suite as a third-party PowerShell collection tool for gathering Microsoft 365 and Azure investigation data. The learning material described these commands:
Connect-365
Get-InboxRule
It also described collecting transport rules with:
Get-TransportRules
The suite supports collection areas such as Unified Audit Log, Admin Audit Log, Mailbox Audit Log, inbox rules, transport rules, message trace logs, identity sign-in and audit logs, Azure activity logs, and registered OAuth applications.

Reference: https://github.com/invictus-ir/Microsoft-Extractor-Suite
5. Reviewing Transport Rules
The Exchange Admin Center path covered in the module is:

Mail flow → Rules

The module also introduced this Exchange Online PowerShell export pattern:
Connect-ExchangeOnline

Get-TransportRule |
  Select-Object -Property Name,Description,CreatedBy,WhenChanged,State |
  Export-Csv -NoTypeInformation TransportRules.csv
This command retrieves transport rules, selects the listed properties, and exports them to a CSV file. It is a snapshot of the selected properties of currently available rules; it does not by itself recover deleted rules or provide every detail of each rule.

The RangeForce material also described the Microsoft-Extractor-Suite commands:
Connect-365
Get-TransportRules
6. Historical Investigation and Audit Logs
Current rule retrieval commands show rules that currently exist. If a rule was deleted, it will not appear in the current rule list. Investigators may need to review relevant Unified Audit Log events to look for recorded creation, modification, or deletion activity. The evidence available depends on audit configuration, permissions, event coverage, and retention.
Example Investigation Workflow
1. Identify the affected mailbox or organization-wide mail flow concern.
2. Review current inbox rules for unexpected forwarding, redirection, deletion, or message movement.
3. Review transport rules for unexpected conditions, actions, recipients, exceptions, and status.
4. Preserve available configuration evidence by exporting current rules to CSV.
5. Review relevant audit events for historical rule changes, including possible deletion.
6. Correlate findings with sign-in activity and message trace information where available.
7. Document the affected account, rule details, timestamps, evidence sources, uncertainty, and recommended next steps.
Security Recommendations
- Restrict administrative access and use least privilege.
- Review inbox and transport rule changes, especially external forwarding and recipient additions.
- Monitor audit events and retain logs according to organizational requirements.
- Verify unusual rules with the mailbox owner or responsible administrator.
- Preserve exported evidence securely and limit access to it.
- Investigate rule conditions and actions rather than relying only on a rule's name.
- Follow the organization's incident response and approval processes before changing or removing rules.
Key Takeaways
- Inbox rules affect an individual mailbox; transport rules affect organization-wide mail flow.
- Get-InboxRule and Get-TransportRule are Exchange Online PowerShell cmdlets for retrieving current rules.
- CSV exports can help preserve and review configuration information.
- Microsoft-Extractor-Suite can collect multiple Microsoft 365 and Azure data sources.
- Unified Audit Log review is important when investigating historical rule activity or deleted rules.
- A suspicious rule is an investigative lead, not conclusive proof of compromise.
