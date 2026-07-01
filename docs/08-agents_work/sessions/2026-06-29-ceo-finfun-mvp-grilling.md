---
date: 2026-06-29
role: ceo
task: finfun-mvp-grilling
type: design-decision-record
status: in-progress (grilling paused for documentation)
participants: Founder (Adam) + CEO (grilling)
research: researcher-finlit-syllabus (3 briefs — syllabus map, gov.il cross-ref, Gefen competitive scan)
qa_verdict: n/a (planning artifact, no code)
---

# FinFun MVP — Design & Decision Record

> Output of a `/grill-me` stress-test of the FinFun plan. Captures what was **locked**, what's still **open**, and the **research** that grounds it. This supersedes the original deck wherever they conflict — the deck's vague/aspirational claims were deliberately narrowed here.

---

## 0. One-paragraph summary

FinFun is a **digital, AI-adaptive, simulation-based** financial-literacy product for Israeli schools, entering a market that **just became mandatory** (Feb 23 2026). The MVP is **~5 mini-games covering the Grade-9 syllabus**, built on **2–3 reusable mechanic templates**, all threaded through **one persistent portfolio** the AI sequences across. The wedge: the government mandated a subject schools can't staff, and the only approved competitors are analog board games and workshops. FinFun's moat is the three things paper can't do — **digital delivery in a class period, AI adaptation, and a portfolio that persists across games.**

---

## 1. Problem framing (sharpened by research)

The original framing ("800K Israeli teens grow up financially illiterate; schools don't teach it") is now **partly outdated and replaced by a stronger truth**:

- **Financial education became a MANDATORY subject on 2026-02-23.** Grade 9 from school year 2026-27 (now); Grade 10 from 2027-28. Responsible body: the **Pedagogical Secretariat (המזכירות הפדגוגית)**.
- **The schools are not ready.** 1 hour/week, ~30 sessions, **no new hours** (carved out of geography in Gr.9), only ~1,000 teachers being trained nationally, and the teachers' union (ארגון המורים) publicly opposes the rollout.
- **The Ministry's own teaching materials are still being written** as of 2026-06-29.

**Reframed problem → wedge:** the gap is no longer "schools don't teach it" — it's *"the government forced every school to teach it, and there's no trained teacher and no finished material in the room."* FinFun is the product that **delivers the mandate where the system can't.** This also opens a ~6–12 month first-mover window before Ministry-blessed material fills the slot.

---

## 2. LOCKED decisions (with rationale)

| # | Decision | Rationale |
|---|----------|-----------|
| **D1** | **AI = scenario generator (Option B), not a game-logic rewriter.** Game engine is fixed; the AI fills *content slots* (dilemma text, numbers, choices) inside strict templates. | Runtime AI-generated game *logic* (Option C) is non-deterministic, unsafe for minors, un-QA-able, slow, expensive. B gives "live" feel without shipping unverified rules to kids. |
| **D2** | **Validation: code gates the math, LLM judges the vibe.** Pipeline: AI generates offline → **deterministic code validator** (compound-interest math, solvability, no dominated choices, age-banded ranges) → **LLM judge** (tone, age-fit, Hebrew clarity) → cache → serve at runtime. | Financial arithmetic has *exact ground truth* — it's a formula, not an opinion. An LLM "judge" of math can rubber-stamp a hallucination; code cannot. The LLM is demoted to the fuzzy layer where it's actually the right tool. **Never generate on the hot path.** |
| **D3** | **Content unit = ~5 mini-games, NOT 50, NOT one big sim.** One mini-game per Grade-9 topic, built on **2–3 reusable mechanic templates** (e.g. allocation, spot-the-threat, grow-over-time). | "50 fun games" = studio-scale, multi-year, and reads as naïveté to anyone who's shipped a game. The market leader (Mifne) has validated *mini-game-per-concept* over 16 years. Templates control cost (= the real "engine" story). **Rule: any mini-game that grows a second system is no longer "mini" — split or kill it.** |
| **D4** | **Architecture = mini-games on top, ONE shared persistent portfolio underneath. Connected, not siloed.** Coins earned in the payslip game *are* the budget in the budgeting game *are* the capital in the compound-interest game. | This is the **moat vs. Mifne**: analog board games physically *cannot* carry a portfolio across titles, and paper can't adapt. Connected mini-games + persistent portfolio + AI sequencing = the gap no competitor fills and the regulator is explicitly asking for. Siloed = "a worse digital Mifne." |
| **D5** | **Pedagogy = stealth learning. Concept baked into the mechanic. NO pop-up quizzes, no info-notes.** Learn taxes by running a household that must pay them, etc. | Bolted-on quizzes are "chocolate-covered broccoli." The Ministry's own stated pedagogy is "experiential learning through simulations, not theoretical instruction." |
| **D6** | **MVP scope = Grade 9 only.** Topics chained into one personal/household economy: **income/payslip → budgeting → consumer temptation (marketing/social pressure) → compound interest/saving → online-fraud event.** | Grade 9 is the live mandate (ships 2026-27). Its topics are personal-finance-centric and chain naturally. Grade 10 (capital markets, stocks, real estate, FX) is a more advanced world → **v2**. |
| **D7** | **Buyer = B2B2G (schools). GTM = the Gefen (גפ"ן) catalog.** Align content to the mandatory core (legitimacy), then get listed on the Ministry program catalog (aim **Green corridor**) so schools buy with existing Gefen budget. | Schools already shop the catalog with allocated budget — far easier than "convince the Ministry to adopt us." Entry point: `pedagogy_partnerships@education.gov.il`. Founder chose this path over B2C (CEO had recommended B2C-first; founder overruled — see Open Risk OR1). |
| **D8** | **Session = one self-contained learning beat per ~45-min class period.** Must run on real school hardware (low-end Chromebooks / personal Android) behind school firewalls. | Confirmed by research: ~45-min slots, ~30 sessions. The device/network reality independently *forces* the offline-validated cached bank from D2 — it's not just safety, it's "will it run in the room." |

---

## 3. OPEN questions (next grills / decisions needed)

| # | Open item | CEO recommendation | Why it matters |
|---|-----------|--------------------|----------------|
| **O1** | **The transfer/reflection mechanism.** How do we guarantee the kid learns the *named* concept and it transfers to real life, vs. just getting good at the game? *(User pivoted before locking this.)* | A short **"mirror" debrief** at the end of each mini-game that *names* what they just did ("you kept money invested → it doubled → that's compound interest"). Not a quiz — a reveal. Doubles as the teacher's evidence. | This is the core bet of the whole company. No quizzes = no explicit learning signal unless we build the reflection bridge. |
| **O2** | **The actual second-to-second game loop** for one mini-game (start with budgeting). Where exactly is the financial decision in the mechanic; how does code detect "they got it." | (next grill) | "Management sim" / "mini-game" is still abstract. Stealth learning lives or dies at the mechanic level. |
| **O3** | **The 2–3 mechanic templates — concretely.** Which mechanic powers which topics. | Draft: *allocation* (budgeting, investing), *spot-the-threat* (fraud, manipulative marketing), *grow-over-time* (compound interest, saving). | Determines build cost and the "engine extensibility" pitch. |
| **O4** | **Live market-data integration** (inflation/FX/indices into the in-game economy). | **Out of MVP.** It's a great v2 story but adds external-API dependency that may be firewall-blocked in schools (D8) and isn't needed to teach Grade-9 concepts. | Deck treats it as core; it's a distraction for the first ship. |
| **O5** | **Social / class-market learning** (peer portfolios, class "stock market"). | **Out of MVP.** Compelling but not needed to prove the core bet; adds multiplayer + privacy complexity. | Deck treats it as core. Defer. |
| **O6** | **Minors' data privacy.** Collecting behavioral/learning data on under-18s through schools → parental consent, Privacy Protection Authority regime, possibly Ministry info-security standards. | Scope a real privacy workstream with a lawyer **before** any school pilot; the school's procurement office will ask on call #1. | B2B2G makes this blocking, not a footnote. |
| **O7** | **Assessment.** No national exam/Bagrut exists for the subject. | Opportunity: FinFun's in-sim **behavioral analytics becomes the assessment the system lacks** — the teacher dashboard's real value. Do **not** claim "Bagrut prep" (unverified). | Resolves the stealth-learning-vs-measurable-outcome tension. |
| **OR1** | **(Risk) School design-partner anchor.** Do we have a committed pilot school/teacher/channel, or is B2B2G aimed at an imagined buyer? *(Question was raised; not answered.)* | Land **one design-partner teacher** before building school-facing features, or run a B2C evidence-gathering loop in parallel. | B2B2G with no design partner is the #1 edtech death. |

---

## 4. Research findings (condensed — full briefs in session thread)

### 4a. Syllabus (Israeli MoE, mandatory 2026-27+)
- **Structure:** one **mandatory Ministry core syllabus** (Gr.9 + Gr.10) **+ a Ministry-curated catalog** of approved external programs (Gefen, tiered Green/Blue/Purple) schools can buy to supplement.
- **Grade 9 topics (MVP target):** money as convention · purchasing power/CPI · inflation · **simple & compound interest** · decision-making (rational vs. emotion/social pressure) · consumer rights · **online-fraud handling** · consumption–happiness/marketing · **personal & family budgeting** · **reading a payslip** · youth labor law.
- **Grade 10 (→ v2):** capital markets (stocks/bonds/indices) · real estate/FX/entrepreneurship · human-capital ROI · investment fraud · banking system/fees/credit · central bank · digital payments · AI & labor market · careers · SMART goals · delayed gratification · sustainable consumption.
- **~70% of concepts are sim-friendly** (deliberation-heavy → tycoon/management/branching).
- **Best existing materials:** ORT (`finteacher.ort.org.il`) — dilemma-structured ("Yoni's Choice", "Roni's Shopping", "One Day"), directly portable to FinFun scenarios.

### 4b. Competitive (Gefen catalog scan)
- **Verdict: the "first digital playable finance sim on the Gefen catalog" land-grab is OPEN — for ~6–12 months.** No competitor on the catalog ships a true digital simulation. The field is board games, workshops, video curricula, podcasts.
- **Closest threats:**
  1. **Mifne (מפנה)** — `mifne4us.com` — 16-yr operator, 8 **physical** board games (grades 3-12), Ministry-approved. **Analog = its ceiling, FinFun's wedge.**
  2. **ORT "להבין את הכסף"** — `money.ort.org.il` — **Gefen #1175 (Green)**, grades 7-12, not a sim *yet* but has the slot + channel + dilemma IP. **Highest-velocity threat → open a partnership conversation early.**
  3. **Heznek "המירוץ למיליון"** — Gefen #13957 — workshop format.
- **Watch:** תרבות כלכלית (`financialculture.co.il`) positions around the 2026 framework.
- **Action:** treat Gefen catalog submission as a **Q3–Q4 2026 milestone**, not year-2.

---

## 5. Recommended next steps

1. **Resolve O1** (lock the named-reflection transfer mechanism) — it's a 2-minute decision and it gates the pedagogy.
2. **Grill O2 / O3** — design the budgeting mini-game loop end-to-end + pin the 2–3 mechanic templates.
3. **Manual research follow-ups** (human, browser): download the 3 Ministry PDFs (Chief Scientist doc, taxes lesson plan, Gefen guide); query the catalog directly for `מפנה` and `סימולציה`; confirm Gefen **price ceilings** (affects unit economics).
4. **Founder-level:** open the **ORT partnership** conversation before they digitize.
5. **Decide O4/O5 in or out** explicitly (CEO recommends both OUT for MVP).
6. **Stand up the O6 privacy workstream** before any pilot.

---

## 6. Confidence & caveats

- Syllabus topic list: **HIGH** on existence/strands (4+ news sources), **MED** on exact lesson sequencing (Ministry granular PDF not yet retrieved).
- Competitive completeness: **MED** — catalog UI is JS-rendered; ~2–5 small providers may be unsurfaced; Mifne's exact Gefen tier unconfirmed.
- No code exists yet; this is a planning artifact. Nothing here has passed a QA gate because nothing is built.
