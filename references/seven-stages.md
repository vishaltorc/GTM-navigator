# The Seven Stages of Outbound: Full Reference

This document breaks down each stage of the 2026 outbound workflow with jargon translations, tool recommendations, benchmarks, and common mistakes. Use this as the reference when walking someone through the outbound process.

---

## Stage 1: Infrastructure Setup ("Building the Mailroom")

### The Problem It Solves
If you send cold emails from your main company email, your domain gets flagged as spam. Your regular business emails start landing in junk folders. Infrastructure setup creates a separate "sending environment" that absorbs the risk of cold outreach while protecting your real email reputation.

### Plain-English Walkthrough

**Step 1: Buy secondary domains.**
You never send outbound from your main website domain (e.g., yourcompany.com). Buy 3–5 similar-looking domains (e.g., getyourcompany.com, yourcompany-team.com). These are your "sending aliases." If one gets flagged, the others keep working, and your real domain stays clean.

Cost: £8–15 per domain per year (Namecheap, Cloudflare, Google Domains).

**Step 2: Set up mailboxes on those domains.**
Each domain gets 2–3 email addresses (e.g., sarah@getyourcompany.com, james@getyourcompany.com). Each mailbox sends a maximum of 30–50 emails per day. You spread the volume across multiple mailboxes to look natural.

Cost: £5–12 per mailbox per month (Google Workspace or Microsoft 365).

**Step 3: Configure DNS records.**
Three records must be set up for every sending domain. This is the technical part — most email platforms walk you through it, or a GTM engineer handles it.

- **SPF** (Sender Policy Framework): Tells receiving email servers "these mail servers are allowed to send email on behalf of this domain." Like an authorised signatory list for a bank account.
- **DKIM** (DomainKeys Identified Mail): Adds a digital signature to every email proving it hasn't been tampered with in transit. Like a wax seal on a letter.
- **DMARC** (Domain-based Message Authentication): Tells receiving servers what to do with emails that fail SPF or DKIM checks (ignore, quarantine, or reject). Like a policy document saying "reject any unsigned cheques."

**Step 4: Set up a custom tracking domain.**
Most outreach tools track when someone opens your email or clicks a link. They do this via a tracking pixel hosted on a domain. The default tracking domains are shared by thousands of senders and carry spam risk. Set up your own (e.g., track.getyourcompany.com).

**Step 5: Warm up your mailboxes.**
Brand new email accounts have zero reputation. Email warmup tools simulate real conversations — sending, opening, replying — to build trust with Gmail, Outlook, etc. This takes 2–4 weeks minimum.

### Tools by Budget

| Tier | Warmup Tool | Email Provider | Annual Cost |
|------|-------------|----------------|-------------|
| Budget | Instantly AI (built-in warmup) | Google Workspace | £1,500–3,000 |
| Mid-range | Warmbox + Mailreach | Google Workspace | £3,000–5,000 |
| Premium | Lemwarm + GlockApps monitoring | Microsoft 365 | £5,000–8,000 |

### Benchmarks (What "Good" Looks Like)
- Inbox placement rate: >90% across Gmail, Outlook, Yahoo
- No domains on blacklists (check via MultiRBL)
- Warmup running for at least 14 days before any live sending
- Bounce rate on first campaign: <2%

### Common Mistakes
- Sending outbound from the primary domain (damages all your business email)
- Skipping warmup and sending 100 emails on day one (instant spam flag)
- Using shared tracking domains (spam risk multiplier)
- Not checking DNS records are propagating correctly

### Damage Control: "I Already Messed Up My Domain"

This happens more often than anyone admits. If you've already sent too many emails too fast, or your bounce rate spiked, or you're landing in spam, here's the recovery playbook:

**Step 1: Check if you're blacklisted.**
Use MultiRBL (multirbl.valli.org) or MXToolbox (mxtoolbox.com/blacklists) to check your sending domain against all major blacklists. If you appear on any, note which ones.

**Step 2: Stop all sending immediately.**
Pause every campaign on the affected domain. Continuing to send from a blacklisted or reputation-damaged domain makes it worse.

**Step 3: Assess the damage.**
- Blacklisted on 1-2 minor lists → Recoverable. Request delisting (most blacklists have a removal form). Timeline: 1-2 weeks.
- Blacklisted on major lists (Spamhaus, Barracuda, SURBL) → Harder to recover. Request delisting, but expect 2-6 weeks. You may need to run warmup again from scratch.
- Primary domain blacklisted → Serious. Your regular business emails are affected. Prioritise delisting. Consider engaging a deliverability consultant.
- Bounce rate exceeded 10%+ on a secondary domain → Likely burned. Abandon the domain and purchase a new one. It's cheaper (£10) than fighting a destroyed reputation.

**Step 4: Request delisting.**
Each blacklist has its own removal process. Most require you to demonstrate the issue is fixed (bad addresses removed, sending volume reduced, authentication records corrected). Submit requests and wait — it's not instant.

**Step 5: Rebuild reputation.**
Once delisted, treat the domain as new. Run warmup for another 2-4 weeks. Start with very low volume (10-20 emails/day). Monitor inbox placement rates before scaling.

**When to abandon vs. rehabilitate:**
- Secondary domain, blacklisted on multiple major lists → Abandon. Buy a new one. £10 vs. weeks of effort.
- Secondary domain, blacklisted on 1-2 minor lists → Rehabilitate. Request delisting + rewarm.
- Primary domain → Always rehabilitate. You can't abandon your main business domain. Get a deliverability expert if needed (expect £500-2,000 for a consultation).

---

## Stage 2: Lead Sourcing ("Building the Prospect List")

### The Problem It Solves
You need a list of the right people to contact — people who match your ideal customer. This isn't a random phone book; it's a curated, targeted list of companies and individuals who are likely to need what you sell.

### Key Concept: ICP (Ideal Customer Profile)
Your ICP is a detailed description of the type of company that gets the most value from your product. It includes:
- **Industry** (e.g., B2B SaaS, fintech, logistics)
- **Company size** (e.g., 50–500 employees)
- **Geography** (e.g., UK, US, DACH region)
- **Growth stage** (e.g., Series A–C, recently funded)
- **Technology signals** (e.g., uses Salesforce, runs on AWS)

Think of your ICP as the "job spec" for the ideal customer, the same way you'd write a job spec before hiring.

### Source Types

| Source | What It Is | Best For | Examples |
|--------|-----------|----------|----------|
| B2B Databases | Large searchable databases of companies and contacts | Broad prospecting at scale | Apollo, ZoomInfo, Cognism, Lusha |
| Directories | Curated lists of companies in specific categories | Finding companies in your exact niche | Clutch, G2, Capterra, Product Hunt |
| Web Scraping | Automated tools that extract data from websites | Niche lists (event attendees, community members) | Apify, PhantomBuster, Clay |
| Intent Data | Platforms that track which companies are actively researching solutions like yours | Timing your outreach to buying signals | Bombora, 6sense, Demandbase, G2 Intent |
| Social Platforms | LinkedIn, Twitter/X | Finding decision-makers, monitoring job changes | LinkedIn Sales Navigator |
| Funding/News | Databases tracking funding rounds and company news | Targeting companies with fresh budget | Crunchbase, PitchBook |

### The 2026 Approach: Signal-Based Sourcing
The old approach: pull a list of 10,000 companies matching your ICP, blast them all.
The 2026 approach: pull ICP-matching companies, then layer on "buying signals" — evidence that they need your solution right now:
- Just raised funding (they have budget)
- Hiring for roles your product supports (they're building the team)
- Using a competitor tool (they already understand the category)
- Leadership change (new exec often means new vendor evaluations)
- Expansion into new markets (they need infrastructure)

Tools like Clay automate this signal layering. You define the signals, Clay monitors and surfaces matching companies in real time.

### Benchmarks
- ICP match rate: ≥80% of your list should genuinely fit your ICP
- Email fill rate: ≥70% of records should have a valid email
- Duplicate rate: <5%
- Weekly list velocity: 500–2,000 new records (depends on your total addressable market)

### Common Mistakes
- Sourcing from only one provider (every database has blind spots)
- Skipping ICP definition and just pulling "anyone in tech" (wastes everything downstream)
- Not de-duplicating across sources (sending the same person two emails from different campaigns)
- Ignoring compliance (GDPR requires lawful basis for processing personal data)

---

## Stage 3: Data Enrichment ("Filling in the Blanks")

### The Problem It Solves
Raw lead data is incomplete. You might have a name and company but no email, or an email but no phone number, or no information about what technology they use. Enrichment fills in the gaps so you can personalise your outreach and qualify whether they're worth contacting.

### Key Concept: Waterfall Enrichment
Instead of relying on one data provider (which might only find 60% of what you need), you query multiple providers in sequence. Provider A fills what it can, then Provider B fills what A missed, then Provider C handles the rest. This is the "waterfall" — data cascading through multiple sources.

Think of it like getting a background check: you check one reference, then a second, then a third. Each one fills gaps the others missed.

### The Waterfall Sequence

| Priority | Provider Type | What It Fills | Typical Fill Rate |
|----------|--------------|---------------|-------------------|
| 1st | B2B database (Apollo, Cognism) | Work email, phone, title, company size | 60–75% |
| 2nd | Email finder (Hunter, Snov.io, Dropcontact) | Work email, email pattern, confidence score | +15–25% incremental |
| 3rd | Social enrichment (LinkedIn, Clearbit) | Bio, social links, recent activity | +10–20% incremental |
| 4th | Company data (Crunchbase, BuiltWith) | Funding, tech stack, recent news | Varies |

### AI-Powered Enrichment (2026 Addition)
Modern enrichment tools (especially Clay) can run AI prompts against each record:
- Generate a one-line company summary from their website
- Identify likely pain points based on role + industry + company stage
- Summarise recent LinkedIn posts to find conversation hooks
- Score ICP fit using a weighted formula across enriched fields

This is what makes 2026 personalisation fundamentally different from template-based outreach. The AI doesn't just fill in {{first_name}} — it researches each prospect and writes a custom opening line.

### Tools by Budget

| Tier | Primary Tool | Supplementary | Annual Cost |
|------|-------------|---------------|-------------|
| Budget | Apollo (built-in enrichment) | Hunter.io | £3,000–5,000 |
| Mid-range | Clay (waterfall across 100+ sources) | Clearbit | £8,000–20,000 |
| Premium | Clay + ZoomInfo + BuiltWith | Crunchbase + 6sense | £25,000–50,000+ |

### Common Mistakes
- Trusting a single source for email addresses (always verify separately)
- Not logging which provider supplied which field (audit trail for GDPR)
- Over-enriching irrelevant fields (you don't need company description if you're not personalising on it)
- Skipping the test batch (always test enrichment on 50–100 records before running the full list)

---

## Stage 4: Email Verification ("Quality Control")

### The Problem It Solves
If you send emails to invalid addresses, they "bounce." Too many bounces (>3%) and email providers flag your domain as spam. Your sender reputation tanks. Your deliverability crashes. Even your good emails stop reaching inboxes. Verification is the quality gate that prevents this.

### The Process

1. **Syntax check**: Remove obviously broken addresses (missing @, typos)
2. **Domain validation**: Check the email domain has valid mail servers
3. **Mailbox verification**: Ping the mail server to confirm the specific mailbox exists
4. **Catch-all detection**: Some domains accept ALL email regardless of the address — these are riskier and need separate handling
5. **Risk scoring**: Each address gets a deliverability risk score

### What to Do With Results

| Result | What It Means | Action | % of List |
|--------|--------------|--------|-----------|
| Valid | Address confirmed working | Include in campaign | 65–80% |
| Invalid | Address doesn't exist | Remove permanently | 5–10% |
| Catch-all | Domain accepts everything — might work, might not | Include cautiously, monitor closely | 10–20% |
| Unknown/Risky | Can't confirm either way | Exclude from first campaigns | 5–10% |
| Role-based (info@, sales@) | Generic inbox, not a person | Exclude from personalised outreach | 2–5% |

### Tools by Budget

| Tier | Tool | Annual Cost |
|------|------|-------------|
| Budget | MillionVerifier | £500–1,000 |
| Mid-range | ZeroBounce or NeverBounce | £1,000–3,000 |
| Premium | Two tools in waterfall (e.g., ZeroBounce → NeverBounce) | £2,000–5,000 |

Always use at least two verification providers. No single tool achieves 100% accuracy; combining two typically reaches 97–99%.

### Benchmarks
- Bounce rate per campaign: <2% (>3% = pause immediately)
- Verification pass rate: >75%
- Re-verification cadence: every 90 days (email addresses go stale)

### Common Mistakes
- Skipping verification to "save time" (costs far more when domains get blacklisted)
- Verifying once and never again (addresses decay at ~2–3% per month)
- Including all catch-all addresses without monitoring (risky)
- Not checking which lead sources produce the most invalid emails

---

## Stage 5: Content & Personalisation ("Writing the Message")

### The Problem It Solves
Generic emails get ignored. The average B2B decision-maker receives 120+ cold emails per week. Your message needs to feel like it was written specifically for them, referencing their company, their situation, and their likely challenges.

### Email Structure Framework

| Element | Purpose | Length | How Personal? |
|---------|---------|--------|---------------|
| Subject Line | Get them to open | 4–8 words | High (include company or trigger) |
| Opening Line | Show you've done research | 1–2 sentences | Very high (custom per prospect) |
| Value Proposition | What you offer in their language | 2–3 sentences | Medium (tailored by persona) |
| Social Proof | Build credibility | 1 sentence | Medium (relevant case study) |
| Call to Action | The ask | 1 sentence | Low (standardised) |

### Personalisation Variables
Standard variables (pulled from your enriched data):
- {{first_name}}, {{company_name}}, {{job_title}}, {{industry}}, {{company_size}}

AI-generated variables (2026 differentiator):
- {{custom_opener}} — AI-written first line based on LinkedIn activity or company news
- {{pain_point}} — Inferred challenge based on role + industry + company stage
- {{trigger_event}} — Recent funding, hiring, product launch used as conversation hook
- {{competitor_reference}} — Current tool identified via tech stack data

### Sequence Structure (The Follow-Up Plan)
Don't send one email and give up. A sequence is a planned series of 4–7 touchpoints over 14–21 days:

| Touch | Timing | Purpose | Tone |
|-------|--------|---------|------|
| Email 1 | Day 1 | Introduce relevance, core value | Conversational, personalised |
| Email 2 | Day 3–4 | Add social proof, case study | Credibility |
| LinkedIn | Day 5–6 | Connect + engage with their content | Social, low-pressure |
| Email 3 | Day 7–8 | Address a pain point, offer insight | Consultative |
| Email 4 | Day 11–12 | Different angle or use case | Persistent, respectful |
| Email 5 (Break-up) | Day 18–21 | Final touch, leave door open | Concise, respectful |

### Common Mistakes
- AI-generated personalisation that hallucinates facts (always spot-check)
- "Bumping" or "just checking in" follow-ups (each email must add new value)
- Spam-trigger words in subject lines ("free," "guaranteed," "limited time")
- More than 1–2 links per email (triggers spam filters)
- Missing unsubscribe link (legal requirement under GDPR, CAN-SPAM, PECR)

---

## Stage 6: Campaign Sequencing & Launch ("Pressing Send")

### The Problem It Solves
You have the infrastructure, the list, the enriched data, the verified emails, and the content. Now you need to send it all — at the right time, at the right volume, across the right channels, without triggering spam filters or sending follow-ups to people who already replied.

### Key Configuration Settings

| Setting | Recommendation | Why |
|---------|---------------|-----|
| Sending window | 08:00–11:00 and 14:00–16:00 (recipient's timezone) | Peak email engagement times |
| Daily send limit | 30–50 per mailbox | Safe deliverability range |
| Delay between emails | 3–7 minutes (random) | Mimics human sending, avoids bot detection |
| Mailbox rotation | Round-robin across all warmed mailboxes | Distributes volume and risk |
| Reply detection | Auto-pause sequence on reply | Prevents awkward follow-ups after someone responds |
| Bounce handling | Auto-remove on hard bounce | Protects sender reputation |

### Multi-Channel Coordination (2026 Imperative)
The best teams don't just email. They coordinate across channels based on account priority:

| Account Tier | Email | LinkedIn | Phone | Direct Mail |
|-------------|-------|----------|-------|-------------|
| Top 50 accounts | Full personalised sequence | Manual connect + engage | Warm call after email open | Gift or handwritten note |
| Next 200 accounts | Full personalised sequence | Semi-automated connect | Call on reply or high engagement | Occasional |
| Remaining ICP | Template with dynamic variables | Automated connect request | No (unless inbound signal) | No |

### Launch Checklist (Do Not Skip)
Before pressing send on any campaign:
- Mailboxes warmed ≥14 days with positive metrics
- DNS records (SPF, DKIM, DMARC) verified
- Inbox placement test: >90% inbox rate
- Email list verified: <2% expected bounce rate
- Personalisation spot-checked on 20–30 sample records
- Unsubscribe link present in all emails
- A/B test variants configured
- Reply handling workflow defined (who responds, how fast)
- CRM integration live

### Tools by Budget

| Tier | Sequencing Tool | LinkedIn Tool | Annual Cost |
|------|----------------|---------------|-------------|
| Budget | Instantly | Manual LinkedIn | £1,000–3,000 |
| Mid-range | Smartlead or Lemlist | Expandi | £5,000–10,000 |
| Premium | Outreach or SalesLoft | Dripify + PhantomBuster | £15,000–30,000 |

---

## Stage 7: Analytics & Optimisation ("Reading the Scoreboard")

### The Problem It Solves
Your first campaign is a hypothesis. Analytics tell you whether that hypothesis is correct and where to adjust. Without measurement, you're guessing. With measurement, you compound improvements over time.

### Core Metrics

| Metric | What It Means | Benchmark | If Below Benchmark |
|--------|--------------|-----------|-------------------|
| Open Rate | % of emails opened | 40–60% | Fix subject line, send time, deliverability |
| Reply Rate | % that replied | 3–8% | Fix opening line, value prop, CTA |
| Positive Reply Rate | % that expressed interest | 1–3% | Fix targeting, offer, personalisation |
| Bounce Rate | % that bounced | <2% | Re-verify list, audit sources |
| Unsubscribe Rate | % that opted out | <1% | Fix relevance, frequency |
| Meeting Booked Rate | % of positive replies → meetings | 30–50% | Fix follow-up speed, scheduling |

### The Optimisation Playbook

**Low open rate (<40%)**:
Test shorter subject lines (3–5 words). Remove spam trigger words. Test sender name formats (first name vs. full name). Adjust send times. Check deliverability with inbox placement test.

**Low reply rate (<2%)**:
Improve opening line personalisation. Simplify value proposition to one benefit. Shorten email to <120 words. Soften CTA ("Worth a quick chat?" not "Book a demo"). Review ICP targeting — low replies often mean wrong audience.

**High bounce rate (>3%)**:
Pause campaign immediately. Re-verify entire list. Audit lead sources. Check domain health. Reduce daily volume until stable.

### Reporting Cadence

| Frequency | Report | Audience | Focus |
|-----------|--------|----------|-------|
| Daily | Campaign health check | SDR team | Bounces, replies, flags |
| Weekly | Performance summary | Sales leadership | Open/reply rates, meetings, A/B results |
| Monthly | Pipeline attribution | Revenue leadership | Pipeline value, cost per meeting, source ROI |
| Quarterly | Strategic review | GTM leadership | ICP validation, channel mix, process improvements |
