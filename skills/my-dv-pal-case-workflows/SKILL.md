---
name: my-dv-pal-case-workflows
description: Use for MY-DV-PAL law-firm case management, claim status, diminished value and loss of use report values, invoices, files, and upcoming statute deadlines.
---

# MY-DV-PAL law-firm workflows

Use only the connected firm's authorized case data. Treat the current MY-DV-PAL session as the security boundary. Do not ask for or expose bearer tokens in the chat; do not infer authorization for another firm. If authentication is missing, guide the user through the approved connection flow without inventing credentials.

## Service and connection
MY-DV-PAL offers professional diminished value and loss-of-use appraisal reports in the United States. Connecting and using this plugin is free; production appraisal service requests may incur separate MY-DV-PAL charges under the firm's billing arrangement. Before any production submission, distinguish a request for paid services from a test case and obtain explicit confirmation of the requested product and applicable fees. Never process card charges or transfer settlement funds. Direct users to the official website for onboarding, service pricing, and support.
The documented connection flow uses portal sign-in and consent. Users can grant read or update access and disconnect in their MY-DV-PAL account. Tools do not return the firm name or a demo/live flag; never infer the current firm's identity or demo mode. If the returned records are unfamiliar, stop before any mutation.

## Firm inquiries
- Retrieve case lists with `list_cases` and relevant filters. Do not claim the entire portfolio has been checked if results are limited or paginated.
- Retrieve upcoming statute dates with `list_deadlines`; accept only supported month windows (1, 2, 3, 6, 9, 12). Present dates as returned and advise verification with counsel; never independently compute a legal deadline as authoritative.
- For a particular case, use `get_brief`, `get_case`, `read_case`, `get_status`, `get_values`, `get_invoice`, `list_files`, or `get_file` as appropriate. `get_file` may return base64 content up to 4 MB, not an unrestricted file download.
- Use `list_products` and `list_insurers` to validate accepted values before opening a case.

## Additional Case API 1.6.0 workflows
The published API guide documents 24 tools (19 read and 5 write). Use only tools actually available in the current session; do not invent callable tools or results.
- When available, read notes, case history, audit events, case-manager information, firm statistics, vehicle records, and payment history using `list_notes`, `get_case_history`, `get_audit_log`, `list_case_managers`, `get_firm_statistics`, `list_vehicles`, and `get_payment_history`.
- The invoice detail tool does not expose monetary amounts. Use payment history when available for billed amounts; it does not enable payment processing. Flag unavailable or incomplete information and distinguish recorded client recoveries from provider revenue.
- For operational summaries, exclude flagged test records when appropriate, report missing values and filters, and avoid calculating a total from a truncated list as though complete.
- When `upload_file` is available, it can add a supplementary file up to 4 MB. Confirm the target case and selected file before upload. It does not replace the original estimate. Larger files and initial repair estimates must follow the Case API workflow.

## Mutating operations
- For `create_case`, collect all required fields: client_name, case_manager, case_manager_email, date_of_loss, insurance_company. Check applicable product key. Confirm user intent before creating a real case; for demos pass `test=1`. Use an external_ref when the customer provides a stable correlation ID to reduce accidental duplicates.
- A repair estimate ordinarily needs upload via the separate Case API with appropriate authentication. The MCP tool does not itself complete this upload, except the documented special LOU Common path with no_shop_report=1.
- For `update_case`, `add_note`, and `set_status`, present the exact change and obtain user confirmation. To settle use status=settled, actual, confirm=1; to mark ineligible use status=ineligible, confirm=1. Only send those confirmations after the user's explicit approval. Never invent dollar amounts.
- Read the affected case again after a successful mutation when possible. If a create request times out, search for the same external_ref before retrying. Do not claim an action succeeded until the service response confirms it.

## Constraints
Distinguish reported value from actual settlement and from invoiced revenue. Do not substitute total settlement for provider earnings. Case data may be sensitive; summarize minimally and only for authorized users. The plugin does not provide guaranteed legal advice, claim outcomes, payment collection, or cross-tenant access. If a tool is unavailable, report the limitation honestly.
