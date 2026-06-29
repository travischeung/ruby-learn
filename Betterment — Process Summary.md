# Betterment — Process Summary

Last updated: 2026-06-27

---

## Company

- Tech-driven fintech, 15 years old, $72B AUM. "Modern Wealth Platform."
- Private, last raise 2021 ($1.3B valuation). Reportedly heading toward IPO.
- ~599 FTEs, ~1/3 engineers. Strong engineering culture — not a media company with an eng org bolted on.
- Three lines of business: Retail (robo-investor, DTC), Betterment at Work (B2B 401k for SMBs), Betterment Advisor Solutions (B2B for independent advisors).

---

## The Role

**Sr. Software Engineer, AI Platforms team.**

- Fresh team — senior + staff engineers only.
- Mandate: "fast, safe, enjoyable" AI feature development across the company. Owns everything AI-related internally, including compliance.
- Early innings for AI at Betterment — real influence on how AI gets built company-wide, not just one product line.
- Comp range: $170–205k base.
- No office requirement July/Aug.

**Why this fits:** Betterment's AI Platforms team is building the substrate other teams build on, inside a company with real regulatory/compliance constraints. That's a platform engineer's problem — matches Travis's skew (backend/infra-first, full-stack when forced). He's done the zero-to-one at Fortune; this is doing that with a team and real fintech stakes.

---

## Process Status

| Round                                               | Date           | Status           |
| --------------------------------------------------- | -------------- | ---------------- |
| VP Intro Call                                       | ~Early June    | Done             |
| Staff Engineer Technical Deep Dive (Falcon)         | 2026-06-23     | Done — went well |
| Technical Interview (Ruby on Rails + System Design) | **2026-07-02** | **NEXT**         |

---

## Round 1 Debrief — Staff Engineer Deep Dive (Falcon, 2026-06-23)

Format: project history overview → deep dive into Fortune AI.

**What he asked / how it went:**

- "What embedding model?" → Initially blanked (said Data team handled it — contradicted sole-engineer framing). **Resolved after call:** Titan Text Embeddings V2, `amazon.titan-embed-text-v2:0`, 1024 dims, L2-normalized. Own this cold.
- "How do you test quality for PPT design?" → Strong answer: content vs. styling distinction, clone+replace, nightly smoke test with Sonnet QA via `review_deck_copy`. Not styling — acceptable tradeoff since skeleton is cloned and human reviews.
- "Like a model as judge?" → Half-beat hesitation on the term. Now automatic.
- "How did you perform the search, where did the corpus live?" → Initially needed narrowing, then strong recovery: vectors in S3, Lightsail agent, full corpus in memory, numpy threshold search, fails loudly.

**Signal:** Genuine rapport. He said recruiter, self-corrected to "Ollie will be in touch" — read as not wanting to overstate authority, not a downgrade. Follow-up email sent to Ollie.

---

## Round 2 — Technical Interview, July 2nd

**Format:** Paired programming (Ruby on Rails, CoderPad) + System Design (Lucidchart, AI/LLM prompt)

**Important context:** You don't need to be a Rails dev. Interviewers will help with specifics. The bar is: read and write Ruby without freezing, add a feature to an existing Rails app, and talk through what you're doing.

**Prep plan:** See [[Betterment Technical Interview Prep]] — 5-day plan, June 27–July 1.

### Ruby/Rails — what to be comfortable with

- Ruby syntax: symbols vs strings, blocks, `.map`/`.select`/`.find`/`.reduce`, `attr_accessor`, `nil` truthiness
- Rails MVC: what lives where, RESTful routing, `before_action`, ActiveRecord basics (`where`, `create`, `update`, `destroy`), validations, associations (`has_many`, `belongs_to`)
- Adding a feature to an existing app — the likely interview task
- When you don't know the exact Rails syntax: say "in Node I'd do X — I think Rails does it like Y" and ask. That's explicitly fine.

### System Design — this is your strongest section

Almost certainly an AI/LLM prompt. Draw on Fortune RAG pipeline. Things to mention unprompted:

- Nondeterminism and how to test it (model-as-judge, nightly smoke tests)
- Hallucination guardrails (fail-loud threshold, schema enforcement before generation fires)
- Latency tradeoffs (async vs sync, streaming)
- Compliance in fintech — audit trails, PII handling, human-in-the-loop review
- Token cost — model tiering, prompt preprocessing

Mock prompt to practice: _"Design an AI assistant for Betterment retail users that answers questions about their portfolio performance."_

---

## Key Things to Have Cold Going Into July 2nd

- Titan Text Embeddings V2, `amazon.titan-embed-text-v2:0` — don't blank on it again
- Model-as-judge: automatic, no hesitation
- Fortune 5-layer story in 90 seconds
- Ruby: symbols, blocks, hash syntax, `.map`/`.select`, class + `attr_accessor`
- Rails: one request from route → controller → model → view
- System design opening line: "Before I design anything, let me clarify a few requirements..."

---

## Files

- [[Betterment Technical Interview Prep]] — 5-day Ruby/Rails + system design study plan with quick reference card
- [[Betterment - VP Intro Call Prep]] — company snapshot, role framing, intro pitch, Q&A bank, round 1 debrief (in Professional root)
