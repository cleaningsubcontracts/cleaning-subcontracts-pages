# Cleaning Subcontracts — Legal Compliance V6

This package expands the website's legal and compliance content. It is a working implementation draft, not legal sign-off. Do not publish the Privacy Policy or Website Terms as final until all square-bracket owner fields are completed and an Australian lawyer has reviewed them.

## Updated
- `privacy.html`: detailed privacy policy aligned to the current Contact and Register forms and known providers.
- `terms.html`: website terms and conditions for the expression-of-interest model. It is not a subcontractor or client agreement.
- `legal-compliance.html`: public compliance overview and owner launch checklist.
- `contact.html`: privacy notice and fallback email below the contact form.
- `register.html`: privacy/document handling notice; explicitly states the current form has no document upload field.
- Footer and sitemap links updated for the compliance hub.

## Known current form facts
- Both forms submit to Web3Forms (`api.web3forms.com/submit`).
- Registration form requests business identity, ABN, services, experience, capability, location, availability and insurance status.
- The inspected registration form does **not** contain a file-upload field. Do not tell applicants to upload documents until a secure upload workflow is configured and tested.
- Current public email known from owner: `cleaningsubcontracts@gmail.com`.

## Must be supplied/verified by owner before publication
1. Full legal entity name and ABN (currently not established / not supplied).
2. Postal/business address and phone number.
3. Dedicated privacy contact email (confirm whether the existing Gmail address is suitable).
4. Whether the Privacy Act 1988 (Cth) applies; assess small business exemption and exceptions, any state/territory laws and client contract requirements.
5. Web3Forms and Cloudflare data locations, subprocessors, retention, security and overseas access/disclosure.
6. Whether analytics, cookies, pixels or other non-essential tracking are enabled. Audit production configuration and update privacy policy accordingly.
7. Define actual retention periods, access restrictions, deletion and privacy/data breach response procedures.
8. Confirm form delivery, who receives submissions, email forwarding, access controls and whether any confirmation emails are configured. No confirmation-email capability is claimed in this package.
9. Configure secure document collection before requesting insurance certificates, police checks or other evidence.
10. Obtain Australian legal review of Privacy Policy, Website Terms, subcontractor agreement and client services agreement.
11. Obtain WHS advice for the actual services, sites, workers and contractual chain.
12. Obtain accounting advice on employee/contractor classification, superannuation guarantee, GST, PAYG, payroll and records.

## Additional operational documents still required before the first job
- Subcontractor master agreement + assignment-specific work order.
- Client services agreement + scope/service specification.
- Contractor classification and superannuation assessment procedure.
- WHS management plan, site risk assessment/JSA, induction and emergency arrangements.
- Chemical register, current SDS, safe handling/storage and PPE procedures where relevant.
- Insurance verification register and expiry alerts.
- Quality inspection, service failure, corrective action and complaint forms.
- Incident, injury and near-miss reporting procedure.
- Privacy collection notice, retention schedule, access/correction procedure and data breach response plan.
- Marketing consent and unsubscribe process for commercial email/SMS.

## Deployment
Static Cloudflare Pages site. Upload the package contents to the existing GitHub repository and let Pages build from the repository root. Test in a staging deployment before switching production. This package does not change DNS, GitHub or Cloudflare settings.
