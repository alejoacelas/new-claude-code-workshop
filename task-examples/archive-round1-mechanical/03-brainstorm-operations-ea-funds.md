# Brainstorm — CEA Operations + EA Funds

Cluster: finance/bookkeeping, HR/recruiting, project management, Salesforce admin/engineering, grants, and EA Funds (Animal Welfare, LTFF, GHW, etc.). Roles include Interim Head of Ops, Head of Finance, Finance Specialist, SF Engineer + Admin, Grants Lead, Biz Ops Manager + Associate, PMs, HR Manager, Recruiting Manager + Recruiters, People Ops Associates, Director of EA Funds, Senior Fund Manager, Fund Chairs.

---

21. **"Reconcile last month's Xero transactions against our Salesforce grant payout records, flag mismatches over $500, and draft correction memos for each in a review folder."**
    Roles: Head of Finance, Finance Specialist, Salesforce Admin
    Why: Xero API + Salesforce access plus a per-row draft-and-review loop across dozens of transactions.

22. **"Go through the 40 CVs in `~/Recruiting/ProgramAssociate2026/applications/` and score each against our rubric in `rubric.md`, outputting a ranked CSV with a two-sentence justification per candidate and flagging anyone with EA-org or ops experience."**
    Roles: Recruiting Manager, Recruiters, HR Manager
    Why: Local PDF batch + rubric file + structured CSV output; too many candidates and too much back-and-forth for one chat window.

23. **"Pull every Long-Term Future Fund grant we've made in the last 18 months from the grants Airtable, cluster them by cause area and grantee type, and generate a portfolio-balance report with charts comparing against our stated strategy doc."**
    Roles: Director of EA Funds, Senior Fund Manager, LTFF Fund Chair
    Why: Airtable API + reading strategy doc + multi-step analysis with intermediate artifacts.

24. **"Process this month's 23 grantee progress reports in `~/EAFunds/AWF/Q1-reports/`, extract milestones/spend/risks into a standardized tracker row per grantee, and flag any that mention delays, scope changes, or unspent funds >20%."**
    Roles: Senior Fund Manager, Grants Lead, Fund Chairs (AWF)
    Why: Folder of PDFs + rubric extraction + threshold flagging across many docs; needs iterative refinement of the tracker schema with human review.

25. **"Check the candidate interview schedule in our Ashby/Greenhouse export against interviewer calendars in Google Calendar, find conflicts and timezone mismatches across the next two weeks of loops, and draft reschedule emails to affected candidates."**
    Roles: Recruiters, People Operations Senior Associates
    Why: ATS export + Google Calendar API + Gmail drafts; multi-system cross-check web Claude can't touch.

26. **"Run reference checks for the five final-round Events Associate candidates: for each, draft a tailored email to their three references pulling specifics from their CV and interview notes, then track responses in a status sheet."**
    Roles: Recruiters, Recruiting Manager
    Why: Per-candidate local files (CV + interview notes) + personalized email drafting + Gmail send + tracking artifact.

27. **"Audit our Salesforce contact and account records for the EA Funds donor database: find duplicates, missing email/country fields, and broken employer links, and output a cleanup CSV I can bulk-upload."**
    Roles: Salesforce Engineer, Salesforce Admin, Business Operations Manager
    Why: Salesforce API/CLI access + large record set + iterative rule refinement.

28. **"Generate Q1 payroll + contractor-payment reconciliation: pull the Xero payroll journal, match against our HR Airtable roster and the signed contractor agreements in Drive, and produce a discrepancy report with the specific line items I need to investigate."**
    Roles: Head of Finance, Finance Specialist, HR Manager
    Why: Three-source cross-check (Xero + Airtable + Drive PDFs) that requires opening contracts to verify rates.

29. **"Read the 15 incoming grant applications in the GHW Fund intake folder, score each against our funding criteria doc, draft a one-page memo per application with recommended decision and key risks, and compile a ranked shortlist with total funding ask vs. budget remaining."**
    Roles: Fund Chairs (GHW), Senior Fund Manager, Grants Lead
    Why: Batch PDF processing + rubric-scoring + per-application artifact generation + budget math across the set.

30. **"Draft an onboarding packet for our incoming Finance Specialist: pull relevant sections from our HR policy Notion, build a personalized 2-week schedule from the team's Google Calendars, collect the Xero/Salesforce/1Password access requests into a checklist, and create the welcome Asana project with tasks assigned to the right owners."**
    Roles: HR Manager, People Operations Senior Associates, Business Operations Associate
    Why: Notion + Calendar + Asana + access-system touching; multi-artifact creation that has to be reviewed and tweaked before handoff.

31. **"Process the 60 invoices sitting in `~/Finance/inbox/` this week: extract vendor/amount/GL code, match each to an approved PO or budget line, draft the Xero bill entries, and queue up payment-run emails to vendors missing bank details."**
    Roles: Finance Specialist, Head of Finance, Business Operations Associate
    Why: Peter Hartree-style bookkeeping/invoicing skill adapted to CEA — local PDF batch + Xero writes + Gmail drafts + per-invoice review loop.
