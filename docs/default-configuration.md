# Default configuration

Create these records in the **Briefing Notes Hub** (*Configuration* area) after importing the solution. Adapt any text to your organization: the agents read profiles and templates every time they run.

## Note templates

In **Sections**, put one section per line as `Heading | guidance | max words`.

### Briefing Note for Information

- **Code:** INFO · **Note type:** Briefing Note for Information · **Maximum words:** 900 · **Sort order:** 10
- **When to use:** The leader needs to be informed about a file, a development or an upcoming event. No decision is asked.

**Sections**

```
Purpose | One or two sentences: what this note informs the recipient about and why now. | 60
Summary | The bottom line in 3-5 bullets the recipient can repeat. | 120
Background | Only the context needed to understand the current situation, with dates. | 200
Current Situation | What is happening now: facts, figures, positions of key stakeholders, each cited. | 250
Considerations | Implications, risks, sensitivities (financial, legal, reputational, intergovernmental or customer). | 180
Next Steps | What happens next, who does it, and when. | 90
```

**Writing rules**

- No recommendation section: this note informs.
- The Summary must stand on its own: a reader who stops there knows the essentials.
- Keep to about two pages.

### Briefing Note for Decision

- **Code:** DEC · **Note type:** Briefing Note for Decision · **Maximum words:** 1300 · **Sort order:** 20
- **When to use:** The leader must make a decision or approve something (funding, a position, an approach, a signature).

**Sections**

```
Purpose | State the decision sought in one sentence ("To seek your approval of…"). | 60
Summary | The issue, the options in one line each, and the recommendation if one is supported. | 150
Background | Context and history needed to decide, with dates. | 200
Issue | What needs to be decided, by when, and what happens if no decision is made. | 150
Options | 2-3 options. For each: description, advantages, disadvantages, cost and risk, all cited. | 400
Recommendation | The recommended option and why. Only if supported by the sources or stated by the requester; otherwise write exactly: "[Recommendation to be confirmed by the program area.]" | 120
Next Steps | What happens once the decision is made, who does it, and when. | 90
```

**Writing rules**

- Present options fairly, including the status quo when relevant.
- Never invent a recommendation, costs or timelines. If options aren't in the sources, ask the requester (clarification) before drafting.
- End the Purpose with the deadline for the decision if one is known.

### Meeting or Event Brief

- **Code:** MTG · **Note type:** Meeting or Event Brief · **Maximum words:** 1200 · **Sort order:** 30
- **When to use:** The leader is attending a meeting, call, visit or event and needs to be prepared.

**Sections**

```
Event Overview | What, when, where, format, duration, who requested it. | 90
Objectives | What the leader wants to achieve (2-4 bullets). | 90
Participants | Who attends, their role and their interest or position, each cited. | 200
Key Messages | 3-5 messages the leader can say, in speakable first-person sentences. | 180
Issues Likely to Be Raised | Each likely question or ask, with a suggested response. | 300
Background | Short context on the relationship or file, with dates. | 200
Logistics and Follow-Up | Logistics known from the sources and follow-ups to plan. | 90
```

**Writing rules**

- Key Messages are written to be spoken aloud.
- If the date, time or participants aren't in the sources or the request, ask for them (clarification).

### Issue Note

- **Code:** ISSUE · **Note type:** Issue Note · **Maximum words:** 700 · **Sort order:** 40
- **When to use:** A sensitive or emerging issue (media, stakeholder, incident, Question Period or shareholder question) where the leader needs lines to use.

**Sections**

```
Issue | One or two sentences describing the issue and why it's sensitive now. | 60
Key Messages | 3-5 short lines the leader can use publicly, consistent with the sources. | 150
If Pressed | 2-4 responsive lines for likely follow-up questions. | 150
Background | Factual context and timeline, each cited. | 200
Facts and Figures | Key numbers with dates and sources, as bullets. | 120
```

**Writing rules**

- Lines must be factual, defensible and non-speculative; never assign blame.
- Only public or releasable information in Key Messages and If Pressed; sensitive context stays in Background.
- Keep to one page if possible.

### Executive Summary (one page)

- **Code:** EXEC · **Note type:** Executive Summary · **Maximum words:** 450 · **Sort order:** 50
- **When to use:** A one-page synthesis of one or more long documents for a senior executive or board member.

**Sections**

```
Bottom Line | The single most important conclusion, in 1-2 sentences. | 50
What You Need to Know | 3-5 bullets with the essential facts, each cited. | 150
Implications | What it means for the organization (financial, operational, customer, risk). | 100
Risks and Unknowns | The main risks and what we don't know yet. | 80
Recommended Actions | Actions supported by the sources, with owners if known; otherwise "[To be confirmed]". | 70
```

**Writing rules**

- Strictly one page: be ruthless.
- Every bullet starts with the point, not the context.

## Briefing profiles

Each profile also needs a **SharePoint site URL**, a **SharePoint library** (for example `Shared Documents`), a **root folder** (for example `Briefing Notes/MDG`) and a **default reviewer email**.

### Ministry of Digital Government

- **Code:** MDG · **Sector:** Public sector · **Default language:** English
- **Description:** Sample public-sector profile: notes for the Minister, the Deputy Minister and Assistant Deputy Ministers.
- **Typical recipients:** Minister; Deputy Minister; Associate Deputy Minister; Assistant Deputy Minister
- **Accent colour:** #26374A · **Document footer:** Ministry of Digital Government · Prepared with AI assistance and reviewed by staff.

**Style guide**

- Write for a busy minister or deputy minister: lead with the bottom line, then the facts that support it.
- Plain language (Canada.ca style): short sentences (average under 20 words), active voice, everyday words. Avoid jargon; spell out every acronym on first use.
- Neutral, non-partisan, factual tone. Never speculate about political motives. Attribute positions to their source ("Stakeholders say…").
- Use headings exactly as the template lists them. Use short paragraphs and "- " bullets for lists of 3 or more items.
- Numbers: use numerals for 10 and over, include units and dates (e.g. "$4.2 million in 2025-26", "as of March 31, 2026").
- Canadian spelling (colour, centre, program). In French, follow the Office québécois de la langue française typography (spaces before : ; ? !).
- Every factual statement must be traceable to a source document: cite it as [S1], [S2]…
- Never write a recommendation the sources or the requester don't support; flag gaps instead.

**Glossary**

```
ADM = Assistant Deputy Minister
DM = Deputy Minister
MO = Minister's Office
PCO = Privy Council Office
TB = Treasury Board
TBS = Treasury Board of Canada Secretariat
MC = Memorandum to Cabinet
QP = Question Period
FTE = full-time equivalent
O&M = operating and maintenance
GBA Plus = Gender-based Analysis Plus
ATIP = Access to Information and Privacy
FPT = federal-provincial-territorial
```

**Classification guidance**

- Mark the note with the classification chosen by the requester (Unclassified, Protected A, Protected B).
- Personal information about identifiable individuals: at least Protected A. Cabinet confidences and advice to ministers: Protected B (Secret is out of scope for this tool).
- If a source looks more sensitive than the chosen classification, say so in the verification notes.

### Contoso Group

- **Code:** CTSO · **Sector:** Private sector · **Default language:** English
- **Description:** Sample private-sector profile: executive briefs for the CEO, the senior leadership team and the board.
- **Typical recipients:** CEO; CFO; COO; SVP; Board of Directors
- **Accent colour:** #0F6CBD · **Document footer:** Contoso Group · Internal · Prepared with AI assistance and reviewed by staff.

**Style guide**

- Write for a C-level executive with five minutes: bottom line first, then the three things that matter, then the ask.
- Crisp business English: short sentences, active voice, no filler, no marketing language.
- Quantify impact (revenue, cost, margin, risk, customers, timeline) wherever the sources allow, with the period and currency.
- Use the template headings. Prefer "- " bullets over long paragraphs; bold nothing.
- Be candid about risks and unknowns; never overstate certainty.
- Cite every fact from the sources as [S1], [S2]…
- Don't invent recommendations, owners or numbers; flag what's missing.

**Glossary**

```
ARR = annual recurring revenue
EBITDA = earnings before interest, taxes, depreciation and amortization
SLT = senior leadership team
QBR = quarterly business review
OKR = objectives and key results
TCO = total cost of ownership
RFP = request for proposal
SLA = service level agreement
YoY = year over year
```

**Classification guidance**

- Internal: default for business information. Confidential: financials not yet public, M&A, personnel matters, customer contracts.
- If a source looks more sensitive than the chosen classification, say so in the verification notes.
