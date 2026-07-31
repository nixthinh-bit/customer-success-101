# Customer Success 101
### A practitioner's guide to the concepts, metrics, and vocabulary of Customer Success

> **Format note:** each `---` block is one slide. This version is structured for professional practitioners seeking a working reference rather than introductory material. Presenter notes sit inside `<!-- -->` and do not display.

---

## Slide 1: Cover

# Customer Success 101

A practitioner's guide to the concepts, metrics, and vocabulary that define the Customer Success profession.

*Thinh Le*
*Customer Success Manager, Enterprise SaaS*

---

## Slide 2: How to use this guide

This guide is structured as a working reference rather than a course. Read it once end to end to build the mental model, then return to individual pages when a specific term surfaces in a meeting or a document.

The material is organized into five parts:

1. The commercial logic behind the Customer Success function
2. The customer lifecycle, stage by stage
3. The metrics the function is measured on
4. How Customer Success teams structure their coverage
5. The competency profile and career trajectory

Each term is presented with a definition, its practical significance, and a worked example, rather than a single-line glossary entry.

---

# PART 1
## The Commercial Logic Behind Customer Success

---

## Slide 3: A structural shift in how software is sold

Under the perpetual license model, software was sold much like capital equipment: a substantial upfront payment, after which the vendor's commercial obligation was largely discharged. Whether the product was subsequently used or left idle had limited bearing on revenue already recognized.

Subscription and cloud delivery altered that structure fundamentally. Revenue is now recognized over time rather than at signature, which means the commercial relationship is renewed, explicitly or tacitly, at every billing cycle. A vendor that disengages after contract signature is exposing recurring revenue that was never contractually guaranteed in the first place.

This single structural shift is the reason an entire discipline was established.

---

## Slide 4: The unit economics that make retention non-negotiable

**Customer Acquisition Cost (CAC)** aggregates marketing spend, sales compensation, and implementation cost attributable to winning a single customer. In most SaaS businesses, CAC payback falls in the range of 12 to 18 months of that customer's recurring revenue.

The implication is direct. A customer who churns before payback is reached represents a net loss on the relationship, not merely forgone future revenue. Aggregated across a portfolio, this is why retention performance is scrutinized by boards and investors with at least the same rigor applied to new bookings.

*Practical significance:* this arithmetic is the underlying business case for staffing a function whose mandate is retention and growth of the installed base, rather than distributing that responsibility across support and sales by default.

---

## Slide 5: Defining the function

**Customer Success Manager (CSM):** the role accountable for ensuring a customer realizes the business outcome the product was purchased to deliver, thereby securing renewal and creating the conditions for expansion.

The operative phrase is *the business outcome the product was purchased to deliver*. Not product functionality. Not customer sentiment. The specific commercial or operational result the customer expected when they signed.

This distinction has practical consequences. A CSM may maintain a cordial, high-frequency relationship with an account that is nonetheless failing to realize value, and that account will still churn. The discipline is measured in outcomes achieved, with sentiment serving as a supporting indicator rather than the objective itself.

---

## Slide 6: Three adjacent roles, three distinct mandates

These functions sit close together in most org charts and are frequently conflated, including by people working alongside them. They answer materially different questions:

| Role | Mandate | Typical trigger |
|---|---|---|
| **Support** | Restore expected product behavior | Customer-initiated |
| **Account Manager** | Manage the commercial relationship: contract, billing, renewal mechanics | Contract event |
| **CSM** | Ensure the customer realizes the intended business outcome | Continuous, initiated by the CSM |

The defining distinction is directional. Support and Account Management are predominantly **reactive**, activated by an inbound event. Customer Success is **proactive** by design: the function is expected to identify risk and unrealized value before the customer articulates either.

---

# PART 2
## The Customer Lifecycle

---

## Slide 7: The five-stage framework

Regardless of industry or deal size, customer relationships progress through five broad stages:

**Kickoff → Onboarding → Adoption → Value Realization → Renewal / Expansion**

Substantively all Customer Success terminology attaches to one of these stages. Locating a term within the framework generally clarifies its meaning without further explanation: Time-to-Value belongs to Onboarding, renewal rate belongs to the final stage, and so on.

This framework functions as the organizing structure for the remainder of the guide. Each subsequent section addresses what occurs at a given stage and what is measured there.

<!-- Render as an SVG diagram in the HTML build; highlight the active stage across slides 8 to 12 -->

---

## Slide 8: Stage 1, Kickoff

Kickoff is the first formal engagement following contract signature, and typically the customer's first working session with the CSM as distinct from the sales team.

Three deliverables belong to this stage, and omitting any of them creates downstream cost:

- **Handover:** the structured transfer of account context and ownership from Sales to Customer Success. Poorly executed handovers, where sales context is lost and the customer is asked to restate requirements, are among the most common early sources of dissatisfaction.
- **Success Plan:** a documented statement, however concise, of what constitutes success for this specific customer and against what timeline.
- **Baseline:** measurement of the customer's current-state metrics, workflows, and constraints prior to implementation.

*Practical significance:* baseline data cannot be reconstructed retroactively. Without it, value delivered at renewal must be argued from anecdote rather than evidence, which materially weakens the commercial position at the point where it matters most.

---

## Slide 9: Stage 2, Onboarding

Onboarding is the process of moving an account from *contracted* to *operational*. A disproportionate share of total churn risk is created or mitigated within this stage.

**Time-to-Value (TTV):** the elapsed time between purchase and the customer's first realized instance of value from the product. It is among the most closely tracked onboarding metrics across the industry.

The mechanism is well understood. Extended time-to-value allows initial momentum to dissipate, erodes the internal credibility of the champion who sponsored the purchase, and increases the probability of quiet disengagement before meaningful adoption occurs.

*Illustration:* a platform whose first value milestone is reached in two days will retain materially better than one requiring a six-week data migration before any user can transact, even where the underlying product capability is comparable.

---

## Slide 10: Stage 3, Adoption

Adoption measures whether contracted capacity is being converted into actual usage.

- **Adoption rate:** the proportion of licensed or intended users actively engaging with the product over a defined period.
- **Feature adoption:** the narrower question of which specific capabilities are in use and which remain untouched.

The distinction carries commercial weight. An account can present acceptable aggregate adoption while remaining at material risk, for instance where usage is confined to baseline functionality available from lower-cost alternatives, and the differentiated capabilities that justified the pricing tier are unused.

*Common analytical error:* treating login frequency as the primary adoption signal. Frequency of access is not evidence of value realization. Adoption measurement should be anchored to the actions that correspond to the customer's intended outcome.

---

## Slide 11: Stage 4, Sustaining and evidencing value

This is the longest stage of the lifecycle and where the majority of a CSM's operating time is spent. The core instruments:

- **Health score:** a composite indicator, typically weighted across usage data, support ticket volume, engagement levels, survey sentiment, and customer-reported business outcomes, used to identify accounts trending toward risk or expansion. It functions as an early-warning instrument rather than a definitive measure.
- **QBR / EBR (Quarterly / Executive Business Review):** a scheduled review in which the CSM and customer step back from operational detail to assess progress against the Success Plan, quantify return on investment, and align on forward priorities.
- **Playbook:** a predefined, repeatable sequence of actions for a recurring scenario, such as a health score decline, a stalled implementation, or the departure of an executive sponsor. Playbooks convert individual judgment into institutional practice.
- **Escalation:** the formal mechanism for elevating an issue in authority or urgency when resolution exceeds the CSM's scope.

*Practical significance:* churn signals typically become observable months in advance of a cancellation decision. The purpose of health scoring is to convert that lead time into intervention capacity. Detection at the renewal window is generally too late to act on.

---

## Slide 12: Stage 5, Renewal and Expansion

The final stage is where preceding execution is settled commercially.

- **Renewal:** the customer commits to a further contract term.
- **Upsell:** the customer moves to a higher tier or increases seat and capacity volume.
- **Cross-sell:** the customer adopts an additional, complementary product from the same vendor.

A useful framing for practitioners: renewal and expansion are not principally renewal-stage activities. They are the scorecard for what was executed at kickoff, onboarding, and adoption. A CSM working to recover a renewal in its final weeks is, in most cases, addressing conditions that were observable and remediable considerably earlier.

---

# PART 3
## The Language of Metrics

---

## Slide 13: Foundational revenue terms

Preceding the Customer Success-specific metrics, several revenue terms recur throughout the discipline:

- **MRR / ARR (Monthly / Annual Recurring Revenue):** predictable subscription revenue, normalized to a monthly or annual basis so that customers on differing billing cycles remain comparable.
- **ACV (Annual Contract Value):** the annualized value of an individual contract, commonly used as the basis for customer segmentation into SMB, mid-market, and enterprise tiers.
- **CLV (Customer Lifetime Value):** total expected revenue from a customer across the full duration of the relationship rather than a single contract term.

These terms recur constantly because they constitute the language finance and executive leadership use to assess whether the Customer Success function is generating adequate return.

---

## Slide 14: Churn, and why the denominator matters

Churn is frequently discussed as a single figure. In practice it is reported two distinct ways, and conflating them produces avoidable confusion in reporting:

- **Logo churn:** the proportion of *accounts* lost, irrespective of contract value.
- **Revenue churn:** the proportion of *recurring revenue* lost, which weights larger accounts proportionally.

*Worked example:* an organization loses ten accounts at $500 per month while retaining one account at $50,000 per month. Logo churn appears severe. Revenue churn is negligible. Neither figure is incorrect; they answer different questions, and disciplined practitioners specify which is being cited.

*Practical significance:* contradictory churn reporting within a single organization is common, and frequently traces to two teams quoting different denominators without stating so.

---

## Slide 15: GRR and NRR, the retention scorecard

These two measures are the most frequently cited in the discipline. They are closely related but answer materially different questions:

- **GRR (Gross Revenue Retention):** the proportion of existing recurring revenue retained across a period, *excluding* any expansion. GRR is bounded at 100%; it measures preservation, not growth.
- **NRR (Net Revenue Retention):** GRR inclusive of expansion revenue from the same cohort. NRR can exceed 100%.

*Worked example:* a cohort represents $100 in recurring revenue at the start of the period. Over the period, $10 churns and the retained customers purchase an additional $20 in expansion.
→ GRR = ($100 − $10) / $100 = **90%**
→ NRR = ($100 − $10 + $20) / $100 = **110%**

---

## Slide 16: Why NRR carries disproportionate weight

NRR above 100% indicates that the installed base is generating growth independently of new customer acquisition. This is a highly capital-efficient growth profile, as it carries none of the acquisition cost described in Slide 4.

For that reason NRR is typically the first metric raised by investors, boards, and executive leadership when assessing the health of a subscription business, often ahead of new bookings. An organization with strong NRR can absorb a weak sales quarter. An organization with weak NRR remains structurally exposed even when new sales perform well, because the installed base is depleting faster than acquisition can replenish it.

---

## Slide 17: Health Score, construction and calibration

Health score was introduced in Slide 11. This page addresses how it is actually constructed.

A health score is rarely a single input. It is typically a weighted composite of signals such as:

- Product usage trajectory (increasing, flat, or declining)
- Support ticket volume and severity distribution
- Engagement quality (meeting attendance, responsiveness, executive participation)
- Survey sentiment (NPS, CSAT; see the following slide)
- Customer-reported business outcomes

Weighting should be calibrated to what has historically predicted churn for the specific product and segment. A self-serve product may weight usage data heavily. A complex enterprise deployment may weight executive engagement more heavily, since sponsor disengagement is frequently the earliest reliable signal available.

*Common implementation error:* constructing the model around whichever data is most readily accessible, rather than the variables demonstrated to correlate with prior churn events.

---

## Slide 18: Sentiment measurement and its limits

Alongside usage and revenue data, most Customer Success functions track sentiment through three standard instruments:

- **NPS (Net Promoter Score):** likelihood of recommendation, intended as a proxy for overall relationship strength.
- **CSAT (Customer Satisfaction Score):** satisfaction with a specific, recent interaction such as a support ticket or an onboarding session.
- **CES (Customer Effort Score):** the effort required to complete a task, on the premise that friction predicts attrition more reliably than moderate dissatisfaction.

*Practical significance, with an important qualification:* favorable sentiment scores are reassuring but do not predict renewal with any reliability. An account can rate every interaction highly and still churn, if the product did not move the commercial metric the customer was accountable for. Unfavorable sentiment, by contrast, is a considerably stronger predictor of attrition. Sentiment is best treated as an early-warning layer rather than as evidence of account health in isolation.

---

# PART 4
## How Customer Success Teams Structure Coverage

---

## Slide 19: Differentiated service models

A function managing thousands of accounts cannot extend dedicated relationship coverage to all of them, nor would doing so be commercially rational given the dispersion in account value and risk. This is addressed through **segmentation** and **engagement models**:

| Model | Operating approach | Typical application |
|---|---|---|
| **High-touch** | One CSM manages a limited portfolio with scheduled reviews and bespoke success plans | Enterprise, high ACV |
| **Low-touch** | One CSM manages dozens of accounts through group sessions and templated engagement | Mid-market |
| **Tech-touch** | Minimal direct human interaction; automated lifecycle communications, in-product guidance, and self-service resources | SMB, low ACV, high volume |

**Segmentation** is the process of assigning accounts to these tiers, typically weighted across ACV, expansion potential, and strategic significance, rather than headcount or company size alone.

---

## Slide 20: Book of Business

**Book of Business:** the portfolio of accounts for which an individual CSM holds accountability.

Portfolio size varies substantially by engagement model:

- High-touch enterprise CSM: typically **5 to 15 accounts**, each representing significant annual contract value.
- Low-touch mid-market CSM: typically **30 to 80 accounts**.
- Tech-touch CSM (also termed Scaled or Digital CSM): nominal accountability for **hundreds to thousands** of accounts, managed predominantly through automation and programmatic intervention.

*Practical significance:* portfolio size is arguably the single strongest determinant of what the role looks like in practice. It dictates whether the work resembles consultative relationship management or the operation of a data-driven, systematized program.

---

## Slide 21: A representative operating week

Applying the preceding concepts, a typical week for a mid-market CSM might comprise:

- Preparing materials and positioning for two or three scheduled business reviews
- Reviewing the health score dashboard and prioritizing accounts that have moved into at-risk status
- Capturing a product defect reported on a customer call and routing it to Product with quantified business impact
- Assembling the commercial case for contracts approaching expiration
- Re-engaging a stalled implementation following the departure of the customer's internal champion

The proportion of this work that is self-initiated rather than inbound is the defining characteristic of the role. That proactive orientation is the core competency the entire discipline is constructed around.

---

# PART 5
## Competency Profile and Career Trajectory

---

## Slide 22: What the role requires

**Core competencies:**
- Written and verbal communication, particularly the ability to translate technical detail for commercial stakeholders
- Data fluency sufficient to interpret dashboards and usage analytics without intermediation
- Product understanding deep enough to diagnose the cause of underperformance rather than escalate it
- Project management discipline across a concurrent portfolio

**Dispositional attributes that correlate with performance:**
- Proactive orientation: identifying and addressing risk before it is raised by the customer
- Tolerance for ambiguity, given that customers frequently have not articulated their own success criteria precisely
- Genuine engagement with solving problems that belong to someone else's organization

**Common entry paths:** Customer Support, Sales, Consulting, Project Management, and to a lesser extent Product.

---

## Slide 23: Career trajectory

The conventional vertical progression:

**CSM → Senior CSM → Team Lead → Head of Customer Success → Chief Customer Officer**

Customer Success also functions as a strong base for lateral movement, given the role's structural overlap with adjacent functions:

- **CS Operations:** for practitioners drawn to systems, tooling, and data architecture over direct relationship management
- **Onboarding Specialist:** for those seeking depth in the highest-leverage lifecycle stage
- **Product Management:** for CSMs who have accumulated substantive insight into customer requirements and constraints
- **Sales / Account Management:** for those most engaged by the expansion and commercial negotiation dimension

The breadth of exposure is precisely what makes the role a flexible foundation for a longer career.

---

## Slide 24: Continue the conversation

If this guide was useful and you would like to go further:

**Connect with me**
LinkedIn: https://www.linkedin.com/in/thinhlk41/

**Ask questions about Customer Success concepts, in your own words**
Chatbot: https://github.com/nixthinh-bit/csm-beyond-features

---

## Appendix: Quick-reference glossary

| Term | Definition |
|---|---|
| ARR / MRR | Annual / monthly recurring revenue |
| ACV | Average annual contract value |
| CLV | Total expected lifetime revenue per customer |
| Logo churn | Proportion of accounts lost |
| Revenue churn | Proportion of recurring revenue lost |
| GRR | Revenue retained excluding expansion; bounded at 100% |
| NRR | Revenue retained including expansion; can exceed 100% |
| TTV | Time-to-Value: elapsed time to first realized value |
| Health Score | Weighted composite indicator of account risk |
| QBR / EBR | Scheduled business review with the customer |
| Playbook | Predefined action sequence for a recurring scenario |
| Escalation | Formal elevation of an issue in authority or urgency |
| Onboarding | Moving an account from contracted to operational |
| Adoption rate | Proportion of intended users actively engaging |
| Expansion | Incremental revenue from the installed base |
| Book of Business | Account portfolio owned by one CSM |
| Segmentation | Assigning accounts to engagement tiers |
| High / Low / Tech-touch | Engagement models by service intensity |
| NPS / CSAT / CES | Sentiment instruments: advocacy / satisfaction / effort |

<!-- Designed as a standalone reference page; consider rendering as a shareable single image -->
