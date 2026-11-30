# November 2026 release coverage and full docs review

Scope: November 1–30, 2026, America/New_York, following PSA `main` first-parent merge history as in the October review. Application snapshot: `6010446ba` (the head of `main` on November 30). First November merge: PR #604 (November 2); last: PR #710 (November 26). Docs base: `70dec99`.

Method: each merge was read from its pull request description and "Customer impact" section, then checked against `docs/architecture/` and the application source for labels, limits and defaults. No workflow-run or production evidence was gathered for this review; a merge to `main` deploys to production, but deploys between November 13 and 14 were delayed by a migration and went live with PR #660. Nothing here was tested against a live tenant.

## Not announced

These shipped behind switches that are off, or are operator-only, and are deliberately absent from customer docs: tenant database context and RLS enforcement, MSP transfer, role-based seat changes, compliance-overage V2, subscription lapse V2, record-retention disposal, control status proposals, Level device posture evidence, evidence-expiry reminders, access-review follow-up tickets, the quote tax basis for agreements, and platform operator tools.

## Mainline inventory

- Dependency maintenance: 11
- Internal, operator-only or switched-off work: 18
- Product, support or security behavior: 36
- **Total: 65 merges**, each mapped below. Several are consolidations: #663 carried #664 and #665; #681 carried #658, #679 and #680; #718 carried #698.

| PSA PR | Merge date (New York) | Commit | Disposition | Coverage / guide |
| --- | --- | --- | --- | --- |
| [604](https://github.com/EmryCyber/PSA/pull/604) | 2026-11-02 | `917bebfe2` | RLS groundwork; no customer workflow | Not announced; enforcement remains off |
| [605](https://github.com/EmryCyber/PSA/pull/605) | 2026-11-02 | `46c191953` | Getting started and mailbox reconnect | settings/email, changelog |
| [607](https://github.com/EmryCyber/PSA/pull/607) | 2026-11-03 | `53e965c3f` | Engineering maintenance | None |
| [608](https://github.com/EmryCyber/PSA/pull/608) | 2026-11-03 | `b335704ef` | Support mailbox ownership | settings/email, changelog |
| [609](https://github.com/EmryCyber/PSA/pull/609) | 2026-11-03 | `b06a4f98b` | RLS readiness checks; remembered-device sign-in preserved | Not announced |
| [610](https://github.com/EmryCyber/PSA/pull/610) | 2026-11-03 | `c75bec031` | Platform operator dialog legibility | None (operator only) |
| [611](https://github.com/EmryCyber/PSA/pull/611) | 2026-11-03 | `1022b5c77` | Trial banner can be closed | msp/billing |
| [612](https://github.com/EmryCyber/PSA/pull/612) | 2026-11-03 | `0a18a35d5` | RLS groundwork, former-client cut-offs; MSP transfer stays off | msp/clients, release notes; transfer not announced |
| [613](https://github.com/EmryCyber/PSA/pull/613) | 2026-11-04 | `24467e64a` | RLS follow-up; former-client Microsoft 365 card | Release notes |
| [614](https://github.com/EmryCyber/PSA/pull/614) | 2026-11-04 | `292758514` | PSA contacts visible unless hidden | psa/companies-contacts |
| [615](https://github.com/EmryCyber/PSA/pull/615) | 2026-11-04 | `f8920c969` | Ticket routing fixes | psa/ticket-routing |
| [618](https://github.com/EmryCyber/PSA/pull/618) | 2026-11-05 | `a1fc3ad98` | Deploy pipeline | None |
| [619](https://github.com/EmryCyber/PSA/pull/619) | 2026-11-05 | `68a2da3f7` | Deploy pipeline | None |
| [616](https://github.com/EmryCyber/PSA/pull/616) | 2026-11-05 | `4e48823cb` | Entra/Graph reads, throttling and schedules | integrations/microsoft-entra, compliance/evidence-collection |
| [617](https://github.com/EmryCyber/PSA/pull/617) | 2026-11-06 | `827812196` | Internal documentation | None |
| [621](https://github.com/EmryCyber/PSA/pull/621) | 2026-11-06 | `30d5a8799` | Dependency maintenance | Grouped under runtime maintenance |
| [625](https://github.com/EmryCyber/PSA/pull/625) | 2026-11-06 | `7700c5c41` | SLA: technician-logged tickets | psa/sla-policies |
| [620](https://github.com/EmryCyber/PSA/pull/620) | 2026-11-06 | `22cb5d4c2` | Deploy pipeline | None |
| [622](https://github.com/EmryCyber/PSA/pull/622) | 2026-11-06 | `ce9f12e46` | CI and preflight | None |
| [623](https://github.com/EmryCyber/PSA/pull/623) | 2026-11-06 | `c030728a6` | Compliance content review and control-page templates | compliance/policies, release notes |
| [626](https://github.com/EmryCyber/PSA/pull/626) | 2026-11-07 | `5bd5322d8` | Zoho Books open to every organization | integrations/zoho-books, integrations/overview, faq |
| [627](https://github.com/EmryCyber/PSA/pull/627) | 2026-11-08 | `2093f6865` | Description and notes fields | Changelog |
| [640](https://github.com/EmryCyber/PSA/pull/640) | 2026-11-10 | `8fb13eb18` | Outlook inbound sync, issue dates, QuickBooks product publishing, vendor fields, To/CC/BCC | psa/calendar, psa/invoices-quotes, psa/service-catalog, psa/tickets |
| [642](https://github.com/EmryCyber/PSA/pull/642) | 2026-11-11 | `6db586f38` | Dependency maintenance | Grouped under runtime maintenance |
| [654](https://github.com/EmryCyber/PSA/pull/654) | 2026-11-12 | `a5e33ff53` | Dependency and runtime maintenance | Grouped under runtime maintenance |
| [655](https://github.com/EmryCyber/PSA/pull/655) | 2026-11-12 | `000b39944` | RLS rehearsal tooling | None |
| [656](https://github.com/EmryCyber/PSA/pull/656) | 2026-11-13 | `417d16fd1` | Agreement on logged time | psa/time-tracking, psa/projects-agreements |
| [659](https://github.com/EmryCyber/PSA/pull/659) | 2026-11-13 | `af18a41e3` | Dependency advisory | Grouped under runtime maintenance |
| [657](https://github.com/EmryCyber/PSA/pull/657) | 2026-11-14 | `fdf0a3325` | Risk assessments, payment reminders, CSAT settings, reply box, shared ticket link | compliance/risk-assessment, psa/invoices-quotes, settings/tickets, psa/tickets |
| [660](https://github.com/EmryCyber/PSA/pull/660) | 2026-11-14 | `1252f39a7` | Migration repair | None |
| [661](https://github.com/EmryCyber/PSA/pull/661) | 2026-11-14 | `8a2e710d4` | Draft lead time; annual lines billed in full | psa/projects-agreements |
| [662](https://github.com/EmryCyber/PSA/pull/662) | 2026-11-14 | `068154d0f` | Incidents from tickets; severity factors | compliance/incidents, psa/tickets |
| [663](https://github.com/EmryCyber/PSA/pull/663) | 2026-11-16 | `adb116e97` | Ticket work as evidence, response targets, Security Evidence report, exceptions, samples, scoping, posture reports; record disposal and status proposals stay off | settings/tickets, psa/reports, compliance/controls, compliance/audit-requests, compliance/frameworks, msp/overview |
| [679](https://github.com/EmryCyber/PSA/pull/679) | 2026-11-19 | `64bf1567a` | Invoicing review fixes | psa/invoices-quotes, changelog |
| [681](https://github.com/EmryCyber/PSA/pull/681) | 2026-11-19 | `6f0ebe39e` | Consolidation: automation groups, calendar stages, Teams app, policy review editor, search; subscription lapse, Level evidence and access-review tickets stay off | psa/automations-and-ai, psa/calendar, integrations/regentra-bot, compliance/policies |
| [667](https://github.com/EmryCyber/PSA/pull/667) | 2026-11-19 | `157a9f07c` | Dependency maintenance; no customer setup change | Grouped under runtime maintenance |
| [682](https://github.com/EmryCyber/PSA/pull/682) | 2026-11-19 | `265a0116d` | Evidence collection fixes | Changelog |
| [683](https://github.com/EmryCyber/PSA/pull/683) | 2026-11-19 | `95c266c4e` | RLS groundwork (dark) | Not announced |
| [685](https://github.com/EmryCyber/PSA/pull/685) | 2026-11-19 | `8bbc56a38` | RLS groundwork (dark) | Not announced |
| [688](https://github.com/EmryCyber/PSA/pull/688) | 2026-11-19 | `9e1145e72` | RLS groundwork (dark) | Not announced |
| [687](https://github.com/EmryCyber/PSA/pull/687) | 2026-11-19 | `63f89f9c2` | Invoice review fixes and Simple template | settings/invoices, psa/invoices-quotes |
| [694](https://github.com/EmryCyber/PSA/pull/694) | 2026-11-19 | `7a034fa3f` | Internal documentation | None |
| [689](https://github.com/EmryCyber/PSA/pull/689) | 2026-11-19 | `cd1a007ea` | Platform operator password reset link | None (operator only) |
| [690](https://github.com/EmryCyber/PSA/pull/690) | 2026-11-19 | `bba804c47` | MFA mandate on context change | Release notes |
| [692](https://github.com/EmryCyber/PSA/pull/692) | 2026-11-19 | `069b83a85` | RLS groundwork (dark) | Not announced |
| [686](https://github.com/EmryCyber/PSA/pull/686) | 2026-11-19 | `dd94f6902` | Customer policy library | compliance/policies |
| [691](https://github.com/EmryCyber/PSA/pull/691) | 2026-11-19 | `ecd01d97b` | MFA setup QR binding | settings/mfa, troubleshooting |
| [671](https://github.com/EmryCyber/PSA/pull/671) | 2026-11-20 | `cd97dd6e2` | Dependency maintenance; no customer setup change | Grouped under runtime maintenance |
| [695](https://github.com/EmryCyber/PSA/pull/695) | 2026-11-20 | `fa2f17a1b` | Internal documentation | None |
| [693](https://github.com/EmryCyber/PSA/pull/693) | 2026-11-20 | `ea5f37183` | Portal Knowledge Base, Hudu article import, network diagrams | psa/knowledge-base, psa/portal, psa/networks, integrations/hudu |
| [696](https://github.com/EmryCyber/PSA/pull/696) | 2026-11-20 | `1d91ee58a` | Internal documentation | None |
| [684](https://github.com/EmryCyber/PSA/pull/684) | 2026-11-20 | `eeefced03` | Dependency maintenance; no customer setup change | Grouped under runtime maintenance |
| [699](https://github.com/EmryCyber/PSA/pull/699) | 2026-11-21 | `0d9ec16a4` | Dead links and mailbox help text | Changelog |
| [714](https://github.com/EmryCyber/PSA/pull/714) | 2026-11-23 | `58c914fcb` | CMMC gap assessments | compliance/gap-assessments |
| [715](https://github.com/EmryCyber/PSA/pull/715) | 2026-11-24 | `f9e174b94` | Unit price fields; unseen ticket badge | psa/tickets, changelog |
| [716](https://github.com/EmryCyber/PSA/pull/716) | 2026-11-24 | `61c05622c` | Gap assessments for every framework; requirement corrections | compliance/gap-assessments, changelog |
| [717](https://github.com/EmryCyber/PSA/pull/717) | 2026-11-25 | `7393bc722` | Ticket @mentions | psa/tickets |
| [697](https://github.com/EmryCyber/PSA/pull/697) | 2026-11-26 | `bf5d329c2` | Policy library, uploads, framework references | compliance/policies |
| [719](https://github.com/EmryCyber/PSA/pull/719) | 2026-11-26 | `b2505bea2` | One invoice a month | psa/projects-agreements, settings/tickets, psa/time-tracking |
| [718](https://github.com/EmryCyber/PSA/pull/718) | 2026-11-26 | `93936eb4d` | Attachments (#698) and dependency maintenance | psa/tickets |
| [720](https://github.com/EmryCyber/PSA/pull/720) | 2026-11-26 | `4be2d102d` | Ticket acknowledgment email | settings/tickets |
| [713](https://github.com/EmryCyber/PSA/pull/713) | 2026-11-26 | `cfa57f7be` | Dependency maintenance; no customer setup change | Grouped under runtime maintenance |
| [712](https://github.com/EmryCyber/PSA/pull/712) | 2026-11-26 | `0ee773f87` | Dependency maintenance; no customer setup change | Grouped under runtime maintenance |
| [711](https://github.com/EmryCyber/PSA/pull/711) | 2026-11-26 | `4e7bc9946` | Dependency maintenance; no customer setup change | Grouped under runtime maintenance |
| [710](https://github.com/EmryCyber/PSA/pull/710) | 2026-11-26 | `6010446ba` | Dependency maintenance; no customer setup change | Grouped under runtime maintenance |

## Full docs review

Every page was checked by script for broken internal links, missing anchors, navigation entries, front matter and unbalanced components (0 problems after this change). Pages were then checked against the application for the claims most likely to drift: menu paths, schedules, limits, counts and defaults. Legal pages were read for consistency only and not edited.

### Corrections to existing pages

| Page | Was | Now |
| --- | --- | --- |
| concepts, faq, introduction, quickstart | Eleven frameworks listed | 13, including CIS Controls and CIS Microsoft 365 |
| integrations/microsoft-entra, psa/portal, troubleshooting | Identity sync every 4 hours | Hourly at :25; compliance directory sync twice daily |
| integrations/level-rmm, troubleshooting | Level sync every 6 hours | Hourly |
| integrations/ninjaone | Offset from the identity sync at :00 | :25 |
| psa/knowledge-base | Document uploads up to 50 MB | 10 MB |
| psa/portal, psa/knowledge-base | Knowledge Base always on the portal | Off until enabled; per-client rule described |
| psa/calendar | Outlook calendar is not imported | Two-way sync described |
| psa/automations-and-ai | All conditions must match; no groups | AND/OR groups and limits |
| compliance/risk-assessment, controls, frameworks | SRA Tool v3.6.1; Low × Moderate = Low | v3.7; Low × Moderate = Moderate |
| integrations/zoho-books, integrations/overview | Available only where enabled | Available to every organization |
| psa/service-catalog, integrations/stripe | Sidebar item "Catalog" | "Products" |
| settings/notification-rules | Settings → Notification Preferences | My account → Notifications |
| settings/organization, troubleshooting | Timezone & Display | Timezone & Onboarding |
| troubleshooting, faq | Passkey-first MFA setup; fixed 12-hour session cap | Choice of method; 4, 8 or 12 hour maximum |
| faq | Accounting sync is QuickBooks or Xero | Adds Zoho Books |
| psa/projects-agreements | Annual lines never bill yearly | Optional once-a-year billing |

### Left for the owner

- `privacy-policy.mdx` named **Settings → Notification Preferences**; corrected to **My account → Notifications** at the owner's request. No other legal text was changed.
- Settings → Email says a shared mailbox works as the support mailbox. PSA PR #699 notes this was not tried against a live tenant.
- A second pass on November 30 re-read the pages that had first been checked only for links and menu paths, and compared them with the application source and its in-app guides. Its corrections are listed under "Second pass" below. Screens were not walked in a browser and nothing was tried against a live tenant or a live provider account.
- No docs page yet covers Questionnaires and the answer library, record retention settings, or the Compliance Portfolio in depth. They are summarized in the release notes.
- `privacy-policy.mdx` lists database backups as kept "up to 30 days"; the application's restore point history is 7 days. The statement is an upper bound and was left alone.

### Second pass (November 30)

| Page | Was | Now |
| --- | --- | --- |
| integrations/stripe | Subscribe to 10 webhook events; "one of three" processors | 12 events, adding `customer.updated` and `customer.deleted`, as the app's setup steps list; processor count removed |
| integrations/microsoft365-sso | Toggle SSO on, type a Tenant ID; a "Force SSO" setting disables passwords | **Connect with Microsoft** detects the tenant; no setting disables password sign-in |
| compliance/acknowledgment-campaigns | Filter recipients by department, location or role; send reminders by hand; integrate DocuSign | Entra groups, individuals and manual entries; reminders are automatic; no third-party e-signature integration |
| compliance/audit-lifecycle | Issues are always created manually | Some overdue reviews and control degradation open issues automatically |
| compliance/reports | PDFs carry the Regentra logo | Your logo; a "Powered by Regentra" credit unless attribution is off |
| compliance/overview, compliance/frameworks | The 2026 HIPAA NPRM described as new mandatory controls and the coming audit standard | A proposal that is not final; today's baseline is the current Security Rule |
| compliance/gap-analysis | Addressable gaps are "good-to-have, but not required" | Addressable is not optional under HIPAA |
| privacy/data-subject-requests, impact-assessments, notices | Eight policy template names that do not match the library; 84 templates; Compliance → Privacy | The library's titles; 105 templates; Compliance → Privacy Rule |
| risk-trust/trust-center | FAQs ordered by drag-and-drop | No reordering control |
| psa/assets | Level sync runs nightly | Hourly |
| psa/password-management | No expiry setting; on the roadmap | **Rotation Reminder** on each entry |
| msp/overview, msp/clients | "ComplianceClientSwitcher" (a component name) | The client switcher |

Checked and found accurate: Xero, Alternative Payments, payment processors, GitHub, Jira, Teams chat bridge (5-minute poll and scopes), Okta, Google Workspace, Proofpoint, Duo, Huntress and NinjaOne thresholds and schedules, access reviews (quarterly schedule and 30-day window), control tests, risk register, API keys and scopes, public API limits, webhook events, retries and the 25-endpoint cap, import and export limits, sessions and MFA.

### Third pass: every page against the app (November 30)

Method. Every bold label in every guide was extracted by script and looked up in the application source: first across the whole app, then against the source folders of the feature each page documents (51 pages mapped to their folders). Each miss was read in the app and either corrected or confirmed as descriptive text. Where a label check exposed a page that had drifted, the whole page was compared with its screen and API. In the other direction, every sidebar item, settings tile and integration card in the app was looked up in the docs.

Limit. A label check proves that the button or field a page names exists. It does not prove every sentence about behavior. Behavior was verified where a schedule, limit, default, status list or role is stated, and on the pages rewritten below.

| Page | Was | Now |
| --- | --- | --- |
| compliance/control-tests | Create a test from a dropdown; click a test for its history; evidence flows to reports | The page lists and runs tests only. No create or edit form and no history screen exist. Manual tests never run by themselves; automated and integration tests are evaluated every four hours from the control's signals |
| psa/service-catalog | Add Item, Create item, a sync icon, Pick from catalog; restore through support | Add product, Push to Stripe, the product search on a line, the four Stripe statuses, and Restore on the row |
| compliance/acknowledgment-campaigns | Click Send Campaign | Send immediately or Schedule for later, then Create & Send |
| psa/tickets | Add Note for internal work | The Internal note tick on the reply box |
| integrations/ninjaone | A "Sync With NinjaOne" button | The NinjaOne RMM card's Resync now |
| integrations/duo, huntress-sat | An "Auth Failed" status | "Background sync failed — authentication" |
| integrations/zoho-books | Tick Zoho Books on new invoices | Send new invoices to Zoho Books by default |
| risk-trust/risk-register | A "Link Assessment" action | No such action; link controls, and see Framework References |
| compliance/policies | Adopt as new version | Adopt as a new version… |
| settings/notification-rules | Only fire for my groups | Only fire for tickets in a technician group I belong to |
| settings/organization | Show tax ID on invoices; State/Region | Show EIN / tax ID on invoices; State / Region |

### App areas with no guide

In the sidebar or settings but not mentioned anywhere in the docs: AI Advisor, Chat Transcripts, Personnel Tasks, Regulatory Updates, Vendors & BAAs (as a screen), the Twilio SMS integration, Data retention settings, and the ticket page's link scan.

Mentioned in passing but without a guide of their own: Questionnaires and the answer library, Certifications, Custom Frameworks, Evidence Map, Remediation, Compliance Team, the compliance Calendar, compliance Asset Inventory and Users, Audit Trail and Activity, the PSA Workspace, the CSAT dashboard, PSA Audit Logs, Regentra AI settings, and the AWS and GCP evidence collectors.

### Fourth pass: guides for undocumented areas (November 30)

New pages, each written from the screen's own labels and API and then label-checked against the app: AI Advisor; Vendors & BAAs; Security Questionnaires (with the answer library); Certifications; Custom Frameworks; Remediation Queue; Compliance Team, Users & Assets (with Personnel Tasks); Regulatory Updates; Compliance Calendar & Audit Trail (with recurring compliance work and Activity); Workspace, Chats, CSAT & Audit Logs; Twilio SMS; AWS & Google Cloud; Regentra AI Settings; Data Retention. A Link scan section was added to the tickets guide.

Notes for the owner:

- Data Retention documents periods and legal holds and states, as the app's own page does, that scheduled deletion is not turned on.
- The Twilio card in the app says a text within 24 hours is added to the existing ticket. The code reopens on a reply to a waiting, resolved or closed ticket and otherwise uses a 30-minute window, so the guide avoids a number. The in-app text may be worth correcting.
- The Control Tests page tells an organization with no tests to "Create one via the API"; there is no create form and the public API has no such endpoint.
- Still without a guide: the Evidence Map beyond its existing section, and the Super Admin console (operator only).


## Fifth pass (2026-11-30)

Method: four angles not used before, against the app at `6010446ba`.

1. **Identifiers the docs quote.** Every backticked value in the guides was looked up in the app source. 28 had no match; all but the ones below are placeholders or values from another vendor's API.
2. **Status and role lists.** Lists in the guides were compared with the schema enums for roles, controls, policies, BAAs, incidents, agreements, time entries, invoices, tickets, assets, ticket channels, knowledge base visibility, audit requests and network records. No differences.
3. **Schedules and limits across pages.** Every "every N", hourly and daily statement (70 lines on 24 pages) was compared with the job triggers. All agree, and no two pages contradict each other.
4. **Behavior claims in the pages written on 2026-11-29.** Limits and rules in Data Retention, Regentra AI, Twilio SMS, Gap Assessments, Questionnaires, Certifications and AWS/GCP were checked against constants and route code. All agree.

Corrections:

- `concepts.mdx`, `compliance/controls.mdx`: example framework references used retired numbering (NIST CSF 1.1 `PR.AC-1`, `PR.AC-7`, `DE.CM-7`; ISO 27001:2013 `A.9.2.1`, `A.16.1.1`). The app ships NIST CSF 2.0 and ISO 27001:2022, so the examples now read `PR.AA-01`, `PR.AA-03`, `A.5.15`, `A.5.24`.

Limits: read against source only. Nothing was run in a browser or a live tenant.

## Sixth pass (2026-11-30)

Method: read every guide outside the release notes, changelog and legal pages, and checked its behavior statements against the app at `6010446ba`: what is available, what a control does, limits, roles, defaults and schedules. Earlier passes checked names; this one checked claims.

Read sentence by sentence: all of `psa/`, `compliance/`, `privacy/`, `risk-trust/`, `msp/`, `settings/`, the top-level pages, and the smaller integration guides (Entra, Microsoft 365 SSO, Level, Okta, Google Workspace, Proofpoint, GitHub, Jira, Hudu, Xero, Zoho Books, Teams Chat Bridge, Regentra Bot routing, Twilio, AWS/GCP, overview).

Checked for limits, thresholds and schedules but not re-read line by line in this pass: QuickBooks, Stripe, Alternative Payments, Payment processors, NinjaOne, Duo, Huntress.

### Corrections

Availability:

- **Twilio SMS** is hard-coded **Coming Soon** in the app with no setup form. The guide gave setup steps. Rewritten as a coming-soon page; SMS removed or marked coming soon in `psa/tickets.mdx`, `psa/overview.mdx` and the integrations overview.
- **Teams Chat Bridge** is in private testing and new connections are blocked. Warning added; overview card corrected.
- **Hudu**: removed the note saying the card may show Coming Soon. It does not.
- **GitHub and Jira** overview cards claimed change-management evidence. They store and validate a credential only.

Behavior:

- **Password vault breach check**: the guide promised alerts to vault admins, a "Breached" flag and acknowledgment. The app checks on save and weekly, and shows a **Pwned** badge. No alert is sent.
- **Managed clients are compliance-only.** `msp/overview.mdx`, `msp/clients.mdx`, `settings/sso.mdx` and `concepts.mdx` described per-client portals, PSA views in a client's context and a portal URL per client. There is one portal per MSP; PSA stays in the MSP organization.
- **Incident notifications**: removed the SEC 8-K row, which the app no longer proposes; noted that GDPR individual notice is tracked on the 72-hour clock.
- **Compliance score**: In Progress counts half and required controls weigh more; the guide said only implemented controls count.
- **Microsoft 365 SSO** does not create users; an unknown Microsoft account is refused.
- **Auditor portal** has no password; the invite link opens it directly until it expires or is revoked.
- **Regentra Bot** also routes for a PSA company with a connected Microsoft 365 tenant; a managed organization is not required.
- **Roles**: a user has one account, one organization and one role. Analyst (EMPLOYEE) does compliance work but cannot approve; two pages called it view-only.
- **Evidence on a control**: the card is **Evidence & Attachments**, with a drop area and **Add Link**. There is no **Add Evidence** button or description field.
- **Compliance reports**: the Generate form has a type, an optional title and sections. No date range or assignee filter.
- **Invoice lines**: there is a **Date** column with an optional end date, not a "Supply date" toggle.
- **Team members**: an admin can resend access with **Reset Password** on the member's row.
- **Access reviews**: **Sync Settings** opens the evidence collection settings; it does not sync.
- **Risk register**: a control's page does not list linked risks.
- **Entra**: per-company buttons are **Connect Microsoft 365** and **Resync now**; the wait is the hourly sync, not four hours; groups are used for contact visibility and campaign targeting.
- **Board view**: shows up to 200 tickets and hides Closed until a filter is set. Replaced a "known issue" entry.
- **Regentra Bot**: a Teams message within 7 days of resolution reopens the ticket.
- Smaller fixes: ticket timer button is **Timer**; work type **After hours**; session setting is **Sign out after inactivity**; PSA dashboard cards; icon size; device matching rule; 30-day unopened-ticket wording; Automations path.

### App issues noticed (not changed)

- **Add Asset** on the Asset Inventory page links to `/psa/assets/new`, which has no page.
- The Twilio card's text and the Control Tests empty state, noted in earlier passes.

Limits: read against source only. Nothing was run in a browser or a live tenant.

## Twilio SMS goes live (2026-11-30)

Pairs with the PSA change that removes the card's Coming Soon flag. Merge this only after that change is deployed. The setup guide is restored and corrected against the code: a later text from the same number joins the same ticket at any age and reopens it from Waiting on Customer, Resolved or Closed; one confirmation text per new ticket; STOP-style opt-out; 200 outbound texts a day per organization. The "30 minutes" and "conversation lapsed" wording in `psa/tickets.mdx` and `faq.mdx` is removed because that rule only applies to conversations with no active ticket.
