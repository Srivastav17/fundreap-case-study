# FundReap: collections tool for Indian small businesses

> **Product case study.** The code is private; this page covers the problem, the product decisions and the results. Live at [fundreap.com](https://fundreap.com). Built solo by [Gaurav Srivastava](https://gauravsrivastava.in).

## The problem

Delayed payment is a ₹10-lakh-crore problem for Indian MSMEs. A 2022 study cited by the ICAI journal puts over ₹10.7 lakh crore, nearly 6% of India's GVA, locked in delayed payments owed to MSMEs. Since 1 April 2024, Section 43B(h) denies a tax deduction for payments to MSMEs made beyond 45 days, so buyers now have a reason to pay on time. Enforcement is uneven, though, so the seller still has to chase.

## The product

Upload a Tally outstanding report and get a collection plan: **who to call, who to message, and who to leave alone**, with ready-to-send WhatsApp messages. The number it sells on is DSO (days sales outstanding).

Self-serve and product-led, by design: no demos and no sales calls.

## Product decisions

| Decision | Choice | Why |
|---|---|---|
| Wedge | Receivables, not leads | No ad-platform approvals needed, and Tally is a local file |
| Data in | Tally file upload | Zero install, no trust barrier, works on day one |
| Messaging | `wa.me` links | Free and instant, and the owner stays in control |
| AI in the core | **None** | Segments, dispute detection, DSO and priority are deterministic maths: cheaper, faster, testable |
| Payments | Razorpay + UPI AutoPay | Fully automatic under ₹15k |
| Growth | Free health check, SEO, CA referrals | No sales team needed |

Explicitly out of the MVP: WhatsApp Business API, live Tally sync, a mobile app, multi-user, other accounting software.

## By the numbers

- **938** automated tests passing
- **164** commits, Aug to Nov 2026
- **7** Tally export formats parsed and asserted identical
- **~10 ms** to analyse a ledger

## Architecture notes

- The analysis engine does no I/O, so the web app and a future MCP server can be thin wrappers over the same core.
- Retention loop: snapshot diffing detects payments without a bank feed, tracks the DSO trend and reconciles customer promises on the next upload.
- A "doctor" command reports what would break in production before each deploy.

**Stack:** Node.js · Tailwind · Razorpay + UPI AutoPay · Resend · Docker on AWS Lightsail

## Sources

[ICAI Journal: Unlocking MSME liquidity through reforms](https://cajournal.icai.org/article-details/unlocking-msme-liquidity-through-reforms) · [KPMG India: Section 43B(h) for MSMEs](https://assets.kpmg.com/content/dam/kpmg/in/pdf/2024/06/boards-imperative-in-implementing-clause-h-under-section-43b-for-msmes.pdf)

More projects: [gauravsrivastava.in/projects](https://gauravsrivastava.in/projects)
