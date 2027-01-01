# Analysis: prop_2026_ccb_ibz_5m

> Template for Proposal Radar. Copy to `analyses/{proposal_id}.md` and fill.  
> Rubric: [docs/09-proposal-radar.md](../../09-proposal-radar.md) · Pipeline: [docs/04-policy-framework.md](../../04-policy-framework.md)

| Field | Value |
|-------|-------|
| **Title** | Move the Centre for Cybersecurity Belgium under the Interior minister, designate it national cyberhub, add €5 million |
| **Actor** | Bernard Quintin, with Prime Minister Bart De Wever on the 3 July 2026 council proposal |
| **Party / body** | MR; federal council of ministers (coalition agreement 2025-2029). 30 Dec press calls Quintin ontslagnemend |
| **Jurisdiction** | federal |
| **Instrument** | package: draft royal decree (authority transfer + national-cyberhub designation) and a separate €5 million operating top-up |
| **Status** | announced. Council approved a draft royal decree on 3 July 2026 and sent it to the Council of State. Press says effect 1 January 2027. Signed text not read |
| **First seen** | 2026-12-30 |
| **Analysis version** | 1 |
| **Primary source** | [Ministerraad 3 July 2026](https://news.belgium.be/nl/wijzigingen-inzake-het-centrum-voor-cybersecurity) (gov_press) · [VRT NWS 30 Dec 2026](https://www.vrt.be/vrtnws/nl/2026/12/30/centrum-voor-cybersecurity-belgie-komt-onder-de-bevoegdheid-van/) (press; queue URL `https://vrtnws.be/p.ew4YGNBoq`) |

**Scores:** clown **3.5** · genius **5.20** · policy_index **+1.70** · rec **`amend`** · score_confidence **medium**

The scored instrument is one package: the reporting-line change the December press leads with, the national-cyberhub designation that sits in the same July draft decree, and the €5 million the minister announced on 30 December. The July communiqué does not mention the money. The VRT piece does not mention the cyberhub.

---

## Steelman (proponent’s best case)

Belgium already has a centre whose job is to watch, coordinate and strengthen cyber security. It was created in 2014 at the Chancellery of the Prime Minister so that a horizontal threat would not sit inside one department. A decade later the threat is no longer a side file. Firms, institutions and citizens are hit every day. The centre itself has described a rising series of reports, including incidents with a national impact, and a national cyber emergency plan that had to be rewritten for current threats and for NIS2. Attackers now use AI. A coordinator that still reports only to the prime minister, beside a security minister who runs the crisis centre, the federal police and civil security, is one more seam in a system that fails at the seams.

The 2025-2029 federal agreement already chose the remedy: group the security powers, including this centre, under the minister of Security and Interior. On 3 July 2026 the council, on a joint proposal of De Wever and Quintin, approved a draft royal decree that does exactly that. The same draft names the centre as Belgium’s national cyberhub. Regulation (EU) 2025/38, the Cyber Solidarity Act, builds a European cybersecurity alert system out of national cyberhubs. Designating the body that is already the national CSIRT and the NIS2 authority is the shortest legal path. Belgium does not invent a second agency. Missions and day-to-day operation stay. What changes is the political roof, plus the administrative and logistical back office of the FPS Interior, so the centre spends less effort on being its own miniature department.

The €5 million is the capacity half of the same sentence. Coordination on a chart does not answer a growing incident load. Extra operating funds, on top of a centre that already exists and already has a legal mandate, are the ordinary way to buy analysts, tooling and supervision capacity without opening a new subsidy window. The minister’s public claim is modest on the legal side and concrete on the money: same tasks, more means, one security minister, and a hub label the EU architecture can plug into.

---

## 1. Problem claim

- **Metric / baseline:** No incident table is in the July council text or in the VRT article. The centre’s own news item of 27 April 2026 (indexed text; direct fetch of ccb.belgium.be was denied) says it received 556 cyber-related reports in 2025, of which 8 had a national impact, and that the series is rising. VRT and Belga quote the minister: incidents are increasing and AI makes them more complex. Staff and budget baselines (IT Daily: about €36.8 million in 2025, €35.4 million in the 2026 draft, 128 FTE in 2025, a path toward about 190) are press and are not used as facts below.
- **Who is hurt:** Operators of essential and important services, other firms, public bodies and citizens who bear downtime, fraud and data loss. The state, if a national-impact incident is coordinated late. The EU alert system, if Belgium wants to join and has not named a single national hub.
- **Type:** state failure (split political authority over a horizontal threat, and a possible missing legal label) sitting on top of a real external threat. Not a transfer fight.
- **Truth of problem diagnosis (0–10):** 6.5
- **Confidence:** Medium on “incidents are up and a national coordinator already exists” (centre’s own figure, widely repeated). Medium on the coalition’s claim that the Chancellery roof is the fragmentation that matters (asserted in the agreement and the communiqué, not measured). Weak on the communiqué’s line that Regulation (EU) 2025/38 obliges every member state to have a cyberhub: Article 4 requires a national cyberhub only when a member state decides to join the European Cybersecurity Alert System, and recital 14 says that participation is voluntary.
- **Sources:** Council communiqué 3 July 2026; VRT NWS 30 Dec 2026; Belga via La Libre 30 Dec 2026; CCB news 27 Apr 2026 (indexed); Regulation (EU) 2025/38, Article 4 and recital 14.

---

## 2. Mechanism

Named mechanism(s): political fragmentation (centre under the prime minister, operational security under Interior); a missing single national entity for the EU alert system; thin operating capacity relative to a rising incident load.

Does the instrument actually attack that mechanism?

Partly, and the parts are not equal.

The hub designation is the clean fit. If Belgium joins the alert system, Article 4 asks for one national entity under the authority of the member state, which may be the CSIRT. Naming the existing centre is the mechanism the regulation describes. The July text is right to do that in the same decree. It is wrong, on the regulation’s own wording, to call the designation an obligation that already binds every member state.

The reporting-line change is a weak fit for “fight fragmentation”. The minister’s December line, via Belga and VRT, is that legal missions and the way the centre works do not change. A new political superior can align priorities with the crisis centre and the federal police. It can also pull a body that was put at the Chancellery in 2014, precisely because cyber runs through economy, justice, defence and the digital agenda, into one security department. Shared administrative support from the FPS Interior is a real overhead saving. It is not resilience.

The €5 million attacks capacity only if it is appropriated and spent on the scarce input (people and detection systems). The December stories do not say which. IT Daily, citing Belga’s silence on the destination, says what the money will buy is unknown, that the De Wever government has been in current affairs since 12 December, and that there is no voted 2027 budget, only provisional credits into the end of March. A round top-up announced in that setting does not yet change the centre’s output.

**mechanism_fit (0–10):** 5.5

---

## 3. Options considered

| ID | Option | One-line effect |
|----|--------|-----------------|
| A | Status quo | Centre stays at the Chancellery, no hub label, no extra €5 million, NIS2 and CSIRT mandates unchanged. |
| B | Abolish / deregulate | Repeal the centre and leave detection and incident response to firms, sectoral CSIRTs and the EU agency. The national CSIRT and NIS2 authority functions are not optional under Directive (EU) 2022/2555, so full abolition is closed. Abolishing the *move* is option A. |
| C | Price / tax reform | Leave the org chart alone and price residual cyber risk (insurance mandates, fees on entities that miss NIS2 reporting). No such price is in this package. |
| D | Conditional transfer | Release extra operating credits only against filled posts or a named system, and claw them back if execution stays low. |
| E | Public provision / invest | Keep the centre, publish the base budget, and fund the capacity gap as a multi-year staff and tooling plan instead of a round €5 million. |
| F | Pilot | Designate the centre as national cyberhub for the EU alert system first; move the political roof only after one year of joint exercises with the crisis centre. |
| G | **This proposal** | Draft royal decree moves the centre under Interior and names it national cyberhub; press adds €5 million and FPS Interior back-office support; missions said to be unchanged; effect claimed for 1 January 2027. |

A is what the coalition agreement already rejected. B is the real “abolish” test and it fails on EU law: Belgium still needs a national CSIRT and a NIS2 authority, so the live question is where that body sits and how it is funded, not whether it exists. C would change private incentives and is a different instrument. D is the minimum fix on the money. E is the honest version of the capacity claim. F separates the part that matches Article 4 from the part that is an org chart. G bundles a sound label, a debatable roof, and an unspecified euro figure.

---

## 4. Evidence table

| Claim | Grade | Source class | Note |
|-------|-------|--------------|------|
| On 3 July 2026 the council approved a draft royal decree moving the CCB from the prime minister to the minister of Security and Interior, and designating it national cyberhub. Draft goes to the Council of State. | Strong | gov_press | news.belgium.be communiqué and the council note of the same afternoon. Page fetch was denied; text taken from the indexed communiqué and the official PDF extract. |
| The centre was created in 2014 at the Chancellery of the Prime Minister. | Strong | gov_press | Same communiqué. CCB national CSIRT charter (January 2026) dates the founding royal decree 10 October 2014. VRT’s “2015” is the looser press date. |
| The 2025-2029 federal agreement groups security powers, including the CCB, under Interior. | Medium | gov_press | Stated in the communiqué. The agreement text was not re-opened for this tick. |
| Regulation (EU) 2025/38 requires every member state to have a national cyberhub. | Weak as stated | gov_press vs primary_law | Communiqué says the regulation imposes it. Article 4 and recital 14: participation in the alert system is voluntary; a state that joins must designate one national cyberhub, which may be the CSIRT. |
| From 1 January 2027 the centre sits under Quintin. Missions and operation unchanged. FPS Interior gives administrative and logistical support. | Medium | press | VRT 30 Dec 2026, read in full. Same facts in Belga (La Libre, De Morgen). IT Daily adds that a final decree of 15 September 2026 “appears from a Chamber bill”. That bill was not opened, so status stays announced. |
| The centre’s budget rises by €5 million in extra operating funds. | Medium for the announcement, weak for the appropriation | press | VRT and Belga. Not in the July communiqué. No budget line read. Business AM’s claim that the €5 million comes from a €40.6 million digital-security reserve is not used. |
| 556 reports in 2025, 8 of national impact, trend up. | Medium | gov (centre site) | CCB news, 27 April 2026, indexed text. Direct fetch denied. |
| About €36.8 million (2025), €35.4 million in the 2026 draft, 128 FTE, hiring underspend per the Court of Audit, caretaker since 12 December, provisional credits to end of March. | Weak | press | IT Daily, 30 Dec 2026, partly “according to PAL” and a BOSA link not opened. Not used as the fiscal baseline. |

**evidence_quality (0–10):** 5.5

The legal move has a government text. The euro amount, the entry-into-force day and the “missions unchanged” sentence are press. The signed decree and the budget article were not read. That is partial evidence on a clear instrument, so the score confidence is medium, not strong.

---

## 5. Distribution & transfer constraint

- Winners: The Interior minister, who gains a portfolio the agreement already promised. The centre, if the €5 million is actually credited and can be spent. Firms and public bodies, if detection and incident support improve. The EU alert system, if the hub label is the gateway to a cross-border hub and Belgium follows through.
- Losers: The prime minister’s chancellery, which loses a direct body. No identified private payer. Taxpayers, for €5 million if it is new money rather than a reallocation inside an unvoted budget. Other federal priorities, one for one, if the credit is real.
- Exit / entry risk for productive base: None in the instrument. NIS2 duties on firms are untouched. No new fee, ban or subsidy for industry.
- New permanent clientele? No. The same public centre is reinforced. The capture channel is ministerial, not a new private beneficiary class.

**capture_risk (0–10):** 4.0

---

## 6. Fiscal

| | Amount | Basis | Confidence |
|--|--------|-------|------------|
| Static cost / save | €5 million | unknown (press: budget “raised” by €5 million of operating funds; not stated as per year or one-off; no line in the July communiqué) | weak |
| Dynamic (behaviour) | qualitative | If the credit hires scarce analysts or extends detection, incident cost can fall. If it sits unspent, or cannot be opened under provisional twelfths, dynamic effect is about zero. | speculative |

IT Daily’s base-budget figures and Business AM’s €40.6 million reserve are not entered in this table.

**fiscal_honesty (0–10):** 5.0. A single public number, not a fantasy and not a hidden cost. Also not a budget: no base, no duration, no split, and a caretaker setting in which a “decision to allocate” is not yet a credit.

### 6b. Taxpayer pain (mandatory when € known)

Unit: `docs/proposal-radar/TAXPAYER_UNIT.md` + `data/taxpayer_unit.csv`  
(Average single FT employee — **employee labour tax only** ≈ €19.4k/yr; net take-home ≈ €29.5k/yr.)

Figure used: the stated **€5,000,000** once. `fiscal_is_saving` = no. If the rise is structural, the same pain repeats each year. If it is a one-off, it does not. The press does not say which.

| Metric | Value | Meaning |
|--------|------:|---------|
| **Belasting-FTE** (`pain_tax_fte`) | 257.7 | Public € ÷ €19,400 employee labour tax. |
| **Nettoloon-jaren** (`pain_net_years`) | 169.5 | Public € ÷ €29,500 net take-home. |
| **Werkminuten** (`pain_work_minutes`) | 2.11 | €5 million ÷ 4.85 million employees ÷ €0.4876 gross per work-minute. About two minutes of work from each employee. |
| € / employee (`pain_eur_per_employee`) | 1.0309 | €5 million ÷ 4.85 million employees. |

- Pain confidence follows the euro confidence: **weak**. N employees is a rounded stock (medium).
- Employee labour tax only. The full wedge is not used.
- Not a revenue instrument, so the labour-tax FTE is the right converter for a spending claim.

---

## 7. Belgian competence & implementation

- Competent level: Federal. The centre is a federal service. NIS2’s national authority and the national CSIRT are federal. A minister-to-minister move inside the federal government does not need a region or a community.
- EU constraint: Directive (EU) 2022/2555 still requires the national authority and CSIRT functions. Regulation (EU) 2025/38’s hub is a condition of joining the alert system, not a licence to shrink those functions. The draft uses the transfer as the moment to apply the label. That is allowed. Calling it an existing obligation on every member state overreads Article 4.
- Admin capacity / dual-structure friction: Press says missions stay and the FPS Interior supplies back office. That is implementable. The open risks are the unread Council of State opinion, the unread signed text (IT Daily’s 15 September date), and money announced while the press describes a caretaker government on provisional credits. A horizontal coordinator under one security minister can drift toward police and crisis work and away from economy and NIS2 supervision even if the statute is copied across unchanged.

**competence_fit (0–10):** 7.5

---

## 8. Scores

| Subscore | 0–10 | One-line reason |
|----------|------|-----------------|
| truth_problem | 6.5 | Incident pressure is real; “the Chancellery roof is the bottleneck” is unmeasured; the EU-obligation sentence is stronger than Article 4. |
| mechanism_fit | 5.5 | Hub label matches a voluntary Article 4 step. An unchanged-mission org move plus an unspecified €5 million only partly matches “resilience” and “less fragmentation”. |
| abundance_ev | 5.5 | A working national CSIRT is a real input to uptime. The expected gain from this package is modest and depends on money that may not be open. |
| fiscal_honesty | 5.0 | €5 million is public and round. No base, no duration, no line, not in the council text. |
| incentive_quality | 6.0 | Funds a public good. Creates no private subsidy and no price on residual risk. No output condition. |
| competence_fit | 7.5 | Right level, existing body, EU label available. Deduct for caretaker credits and for parking a horizontal mandate inside one FPS. |
| evidence_quality | 5.5 | Government communiqué for the decree. Press for the euro, the date and “missions unchanged”. Signed text and budget article unread. |
| capture_risk | 4.0 | No new private clientele. Real risk that Interior ownership narrows a centre that was put at the Chancellery to stay cross-cutting. |

Weights: `0.25*abundance_ev + 0.20*mechanism_fit + 0.15*incentive_quality + 0.15*fiscal_honesty + 0.10*truth_problem + 0.10*competence_fit + 0.05*evidence_quality − 0.15*capture_risk`.

`0.25*5.5 + 0.20*5.5 + 0.15*6.0 + 0.15*5.0 + 0.10*6.5 + 0.10*7.5 + 0.05*5.5 − 0.15*4.0 = 5.20`.

| Public | Score | Reason |
|--------|-------|--------|
| **Clownpoints** | 3.5/10 | Rhetoric (fragmentation, citizen protection, an EU duty) runs ahead of an instrument that keeps missions as they are and adds a round sum. The hub label and the existing mandate keep it out of theatre. |
| **Genius score** | 5.20/10 | Right level, right body, a legal label that can be useful, a small and poorly specified top-up. |
| **policy_index** | +1.70 | 5.20 − 3.5. Mixed. Twijfel band. |

**score_confidence:** medium. Clear council text for the transfer and the hub. The €5 million and the 1 January effect are press paraphrase. Not strong, because the signed decree and the credit are unread. Not weak, because the instrument is not fuzzy and not press-only.

---

## 9. Recommendation

`amend`

Keep the designation of the existing centre as national cyberhub if Belgium is actually joining the European Cybersecurity Alert System, and say that in those words. Keep a cross-government coordination duty in the decree so Interior custody does not quietly narrow the 2014 mandate. Do not treat the roof change as the resilience policy.

On the money: publish the base appropriation, say whether €5 million is one-off or structural, and release it against filled posts or a named system (CSIRT capacity, early warning, NIS2 supervision), with the unused part returning if it cannot be spent. Until that sentence exists, the euro claim is a press figure, not a programme.

---

## 10. Falsifier

> We reverse this assessment if, by the close of the 2027 budget year, the signed royal decree narrows the centre’s legal missions, or the €5 million is neither appropriated nor replaced by an equal credit, or national-impact incidents keep rising while any extra credit goes largely unspent.

---

## 11. Open questions

- What did the Council of State say, and is the signed royal decree the 15 September 2026 text IT Daily attributes to a Chamber bill?
- Is the €5 million in a budget article, is it annual, and is it new money or a shift inside provisional credits?
- What is the centre’s voted base and its execution rate? The hiring-underspend claim is press and would cut abundance_ev if the Court of Audit text confirms it.
- Is Belgium joining a cross-border cyber hub, or only applying the national label?
- Does “administrative support from the FPS Interior” move staff and procurement onto the FPS, or is it a service-level agreement?

---

## 12. DOGE links

- No leaderboard or commitment id. This is an operating top-up and a reporting-line change for an existing federal centre, not a new subsidy clientele.

## 13. Publish checklist

- [x] Steelman **extensive** (not 3 lines)
- [x] Critique maps **stated ambition → mechanism → ROI/evidence**
- [x] Abolish / do nothing considered
- [x] Confidence tags on factual claims
- [x] Transfer/exit constraint checked
- [x] No invented euros
- [x] Taxpayer pain filled or honestly blank
- [x] Same rubric as other parties
- [x] Falsifier written
