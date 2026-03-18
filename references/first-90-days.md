# First 90 Days: Building a GTM Engine from Scratch

This playbook is for the person who just got hired as VP of Sales, Head of Growth, or GTM lead at a company that needs to build (or rebuild) its go-to-market engine. It assumes B2B SaaS/tech as the default, with notes for service businesses where the approach differs.

The single biggest mistake: trying to scale before validating. Spend the first 60 days getting the system right on small numbers. Scale in month 3.

---

## The Weekend Sprint: Minimum Viable Outbound (Zero Budget)

Not everyone wants a 90-day plan. If you're a founder who just wants to test whether outbound works for your product before investing properly, here's the absolute minimum — doable in a weekend, costs nothing.

**Important:** This is a MESSAGE TEST, not a campaign. You're testing whether your value proposition resonates with your target audience. You are NOT building infrastructure or sending at scale.

1. **Define your target in 3 bullet points** (10 minutes). Who are you trying to reach? What's their title? What size company? Don't overthink this — write it in plain English. Example: "Marketing directors at B2B SaaS companies with 50-200 employees in the UK."

2. **Sign up for Apollo free tier** (5 minutes). Apollo gives you limited free searches. This is enough for a test.

3. **Find 20-30 matching contacts** (30 minutes). Use Apollo's filters to find people matching your 3 bullet points. Export their names, companies, titles, and emails.

4. **Eyeball the list** (15 minutes). Open the export. Do these look like real people you'd actually want as customers? If more than half look wrong, your targeting is off — tighten the filters and try again.

5. **Write 3 short emails** (1 hour). One introduction email, one follow-up with a different angle, one final "break-up" email. Keep each under 120 words. Use the structure: personalised opener (1 sentence about them) → value proposition (1-2 sentences about how you help) → call to action (1 sentence asking for a reply or short call).

6. **Send manually from your regular email to 10-15 people** (30 minutes). Yes, manually. One by one. From your personal or work email. This tiny volume won't damage your deliverability. Personalise the opener for each one.

7. **Wait 5 business days. Read the results.**
   - 2+ positive replies out of 10-15 → Your message resonates. Worth investing in the proper 7-stage setup.
   - 0-1 replies → Your message, targeting, or both need work. Revise and test again before investing in tools.
   - Multiple "not interested" or "wrong person" replies → Your ICP targeting is off. Go back to step 1.

**What you're NOT doing in a weekend sprint:**
- Buying secondary domains (not needed for 10-15 emails)
- Setting up DNS records (not needed at this volume)
- Using a sequencing tool (manual is fine for a test)
- Enriching data beyond what Apollo provides (overkill for a test)
- Sending more than 15-20 emails (this is a test, not a campaign)

**DO NOT** send 100+ cold emails from your personal domain as a "test." That's not a test — that's an uncontrolled campaign that will damage your sender reputation. The weekend sprint works BECAUSE it's small.

If the sprint validates your message, proceed to the full 90-day plan below.

---

## Phase 1: Days 1–30 — Audit & Foundation

The goal of Month 1 is to understand what exists, define who you're targeting, and build the infrastructure. You should NOT send a single cold email during this phase.

### Week 1–2: Understand the Current State

1. **Audit the existing customer base.** Who are your best customers today? What do they have in common? How did they find you? This is the raw material for your ICP.
2. **Interview the sales team (if one exists).** What objections do they hear? What closes deals? What kills them? Who's the typical buyer?
3. **Interview 5-10 existing customers.** Ask: Why did you buy? What problem were you solving? What alternatives did you consider? What almost stopped you?
4. **Audit existing tools.** What CRM, email tools, data providers are already in place? What's being used vs. shelfware? What's the annual spend?
5. **Audit existing data.** How clean is the CRM? How many contacts? How old? What fields are populated?

### Week 2–3: Define the ICP (Ideal Customer Profile)

Your ICP is the single most important document in your GTM. Everything downstream depends on it.

Build it from your customer audit:
- **Industry:** Which verticals are your best customers in?
- **Company size:** Revenue range? Employee count?
- **Geography:** Where are they based? Where can you actually sell and support?
- **Growth stage:** Bootstrapped? Funded? Enterprise?
- **Technology signals:** What tools do they use? What does their tech stack look like?
- **Buying triggers:** What events typically precede a purchase? (Funding, hiring, new exec, expansion)
- **Decision maker:** What's the title of the person who signs? Who influences?

Write this up in one page. Get executive sign-off. This is your targeting filter for everything that follows.

*Service businesses: Your ICP is often narrower and more relationship-dependent. Add "referral likelihood" and "repeat engagement potential" as criteria. A consulting firm's best clients aren't just those who buy once — they're those who come back and refer.*

### Week 3–4: Build Infrastructure

If you're planning to run outbound (and most B2B companies should have at least some outbound motion):

1. **Purchase 3-5 secondary domains** (never send cold email from your primary domain)
2. **Set up 2-3 mailboxes per domain** on Google Workspace or Microsoft 365
3. **Configure DNS records** (SPF, DKIM, DMARC) for every domain
4. **Set up custom tracking domain** for email click tracking
5. **Start warming up all mailboxes** — this takes 2-4 weeks, so start now even if you're not ready to send

Budget estimate for infrastructure: £1,000–3,000 for the first year (domains + email accounts + warmup tool).

### Month 1 Deliverables
- One-page ICP document (signed off by CEO/CRO)
- Tool audit with recommendations (keep / replace / add)
- Infrastructure set up and warming
- Customer interview insights documented
- First draft of target account list (100-200 companies matching ICP)

---

## Phase 2: Days 31–60 — Build & Test

The goal of Month 2 is to build the outbound machine and run small-scale test campaigns. You're testing the ICP, the messaging, the tools, and the process — not trying to hit quota.

### Week 5–6: Source & Enrich Your First List

1. **Pull your first prospect list** from a B2B database (Apollo for budget, Cognism for EU, ZoomInfo for enterprise). Aim for 500–1,000 records matching your ICP.
2. **Enrich the data** — fill in missing emails, phone numbers, company details. If budget allows, use Clay for waterfall enrichment across multiple providers.
3. **Verify all email addresses** through at least one verification tool (ZeroBounce, NeverBounce, MillionVerifier). Remove anything invalid or risky.
4. **Spot-check 30-50 records manually.** Are these actually ICP-fit companies? Are the contacts real decision-makers? If >20% are off-target, your sourcing filters need work.

### Week 6–7: Write Your First Sequences

1. **Write 2-3 email sequences** targeting different personas within your ICP. Use the five-element framework: subject line, personalised opener, value proposition, social proof, call to action.
2. **Create personalisation variables.** At minimum: {{first_name}}, {{company_name}}, {{custom_opener}} based on a relevant trigger or observation.
3. **Write 4-5 emails per sequence** spread across 14-21 days. Each email adds new value — no "just bumping this" follow-ups.
4. **Run all copy through a spam checker** before loading into your sequencing tool.
5. **Set up A/B tests** on subject lines and opening lines for your first campaign.

### Week 7–8: Launch Test Campaigns

1. **Send to a small batch first** — 200-500 prospects, not thousands. This is a test.
2. **Configure sending properly:** 30-50 emails per mailbox per day, 3-7 minute random delays, round-robin across mailboxes.
3. **Set up reply handling.** Who responds to replies? What's the SLA? Have a process BEFORE replies come in.
4. **Monitor daily:** Open rates, reply rates, bounce rates. If bounce rate exceeds 3%, pause and investigate.

### Hiring Decision: GTM Engineer / RevOps

By Week 6, you should know whether you need a dedicated person managing the outbound system. If you're planning to scale beyond 1,000 prospects/month, the answer is almost certainly yes. This person manages the tools, data flows, automation, and reporting — freeing you to focus on strategy, messaging, and closing.

*Service businesses: Your test campaign should be much smaller (50-100 highly targeted prospects) with much heavier personalisation. Consider pairing email with a LinkedIn connection + personal message. The sequence should feel like networking, not mass outreach.*

### Month 2 Deliverables
- First 500-1,000 prospects sourced, enriched, verified
- 2-3 email sequences written and loaded
- Test campaigns live with daily monitoring
- Initial data: open rates, reply rates, bounce rates
- Reply handling process documented
- Hiring plan for GTM Engineer / RevOps (if needed)

---

## Phase 3: Days 61–90 — Optimise & Scale

The goal of Month 3 is to read the data from your test campaigns, fix what's broken, and scale what's working.

### Week 9–10: Analyse & Fix

Read the numbers from your test campaigns against these benchmarks:

| Metric | Target | If Below | Fix |
|--------|--------|----------|-----|
| Open rate | 40-60% | <40% | Subject lines, send times, deliverability |
| Reply rate | 3-8% | <2% | Opening line, value prop, CTA, targeting |
| Positive reply rate | 1-3% | <1% | ICP accuracy, offer, personalisation depth |
| Bounce rate | <2% | >3% | Verification quality, source audit |

Common fixes at this stage:
- **Low opens:** Your subject lines are generic or your deliverability is compromised. Test 3-5 word subject lines with the company name or a trigger event.
- **Low replies:** Your opening line isn't relevant enough. Move from generic personalisation (name + company) to trigger-based personalisation (recent funding, job post, tech change).
- **High bounces:** Your email verification missed something. Re-verify with a second provider. Check which lead source is producing bad data.
- **Wrong audience replying:** Your ICP is off. Tighten firmographic filters. Talk to the sales team about which replies are actually convertible.

### Week 10-11: Scale What Works

Once you've identified a sequence that's performing at or above benchmark:
1. **Increase volume gradually** — add 500-1,000 new prospects per week, not all at once
2. **Add new mailboxes** if you need more daily sending capacity
3. **Expand to new ICP segments** — test adjacent verticals or personas
4. **Add channels** — if email is working, layer in LinkedIn touchpoints for your top-tier accounts
5. **Automate enrichment** — set up recurring Clay workflows or Apollo integrations that refresh your list weekly

### Week 11-12: Build Reporting & Cadence

1. **Build a dashboard** showing pipeline from outbound: emails sent → replies → meetings → opportunities → revenue
2. **Establish weekly review** with the team: what's working, what's not, what are we testing next week
3. **Set up monthly pipeline attribution** report for leadership: how much pipeline did outbound generate, at what cost
4. **Document the playbook** — write down what's working so it's not trapped in your head. This becomes the operating manual for new hires.

### Month 3 Deliverables
- Optimised sequences based on data (not guesses)
- Scaling plan with volume targets for next quarter
- Reporting dashboard live
- Weekly review cadence established
- Documented playbook (ICP → sourcing → enrichment → verification → content → sequencing → analytics)
- Q2 targets and hiring plan

---

## Budget Guide: What This Costs

| Budget Tier | Monthly Tool Spend | What You Get |
|-------------|-------------------|-------------|
| Bootstrap (<£400/mo) | Apollo free tier + Instantly starter + MillionVerifier | Basic outbound. 500-1,000 prospects/month. Manual enrichment. Works for testing. |
| Growth (£400-1,500/mo) | Apollo paid + Instantly growth + Clay starter + ZeroBounce | Proper outbound. 1,000-5,000 prospects/month. AI enrichment. LinkedIn tool. Scales to a small team. |
| Scale (£1,500-5,000/mo) | Clay pro + Smartlead/Lemlist + Cognism or ZoomInfo + Expandi + HubSpot | Full-stack outbound. 5,000+ prospects/month. Multi-channel. Detailed analytics. Needs a GTM Engineer to manage. |

Add £50K-80K/year salary cost if hiring a dedicated GTM Engineer / RevOps person. Most companies at Growth tier can have a founder or sales lead manage the stack part-time. At Scale tier, a dedicated person is essential.

---

## Compliance Routing Guide

Before launching any campaign, check which regulations apply based on who you're targeting:

| Your Targets | Primary Law | Key Requirements |
|-------------|------------|-----------------|
| EU/UK individuals (B2B) | GDPR + PECR | Lawful basis (legitimate interest for B2B). Must include opt-out. Document a Legitimate Interest Assessment (LIA). B2B emails to corporate addresses OK under PECR with opt-out. |
| EU/UK individuals (B2C) | GDPR + PECR | Requires prior consent. Cold email to consumers is effectively banned without opt-in. |
| US individuals | CAN-SPAM | Must include: accurate sender info, physical postal address, working unsubscribe link. No prior consent needed. |
| California residents | CAN-SPAM + CCPA/CPRA | CAN-SPAM rules + must offer "Do Not Sell" mechanism. Document data processing. |
| Canadian individuals | CASL | Requires express or implied consent. Implied consent has limited validity (2 years for business inquiry). Stricter than CAN-SPAM. |
| Australian individuals | Spam Act 2003 | Requires prior consent for commercial emails. Includes unsubscribe requirement. |

**Universal rules (apply everywhere):**
- Maintain a suppression list of all opt-outs, synchronised across all sending platforms
- Never sell or share email addresses without consent
- Include a working unsubscribe mechanism in every email
- Review compliance posture quarterly with legal counsel
- When in doubt, get legal advice specific to your jurisdiction
