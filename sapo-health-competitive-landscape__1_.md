# Sapo Health: Competitive Landscape

**Last updated: August 11, 2026**
Compiled from project market research (deep research run August 7, 2026, plus competitive analysis late July 2026). Vendor performance figures are marketing claims unless noted otherwise.

Sapo's positioning reference: vendor-neutral, multi-EHR, cross-team readiness-state control plane operating in the 72-hour pre-surgical window, sitting alongside the EMR. The wedge is architectural, not "AI reduces cancellations," which Tier 1 already owns as messaging.

---

## Quick-Scan Comparison Table

| Company | Tier | Stage / Funding | Customers / Footprint | Positioning | Threat to Sapo |
|---|---|---|---|---|---|
| Qventus | 1 - Direct | Series D, $105M (KKR, Jan 2025); $200M lifetime | Northwestern, Banner, OhioHealth, Allina, HonorHealth, Eisenhower | PCC product: 72-hr cancellation reduction "up to 40%," voice AI agents in EHR | Highest. Owns the exact wedge messaging; limited by PAT-nurse, Epic/Oracle-embedded model |
| Epic Systems | 2 - Incumbent | Private, dominant EHR | 85%+ of customers use Epic AI | Agent Factory (previewed HIMSS 2026), OpTime, OR Capacity, OR Marketplace | Medium-term. Est. 12-24 mo from GA perioperative orchestration agent |
| LeanTaaS (+ Hospital IQ) | 2 - Incumbent | Bain-backed; $1B+ valuation (2023 acquisition) | 180+ health systems, 4,500 ORs | iQueue capacity/utilization analytics, block management; ~$200K/OR claims | Adjacent. Analytics-led, not readiness orchestration |
| Oracle Health | 2 - Incumbent | Public (Oracle) | Cerner install base | Perioperative scheduling + anesthesia; Theator "Surgery-to-Text" (Jun 2026) | Adjacent. Documentation/scheduling-centric |
| Pip Care | 3 - Adjacent | Series A, $5M (Oct 2024); ~$13.1M total | UPMC-affiliated | Patient-facing prehab and coaching | Low. Not a cross-team control plane |
| Preop.ai (MMF Systems) | 3 - Adjacent | Not surfaced | Not surfaced | Pre-op document aggregation "between physician offices and the EHR" | Low-medium. Closest "alongside EMR" framing, but document-centric |
| VitVio | 4 - New entrant | Seed, $8M (Oct 2025; Bek, LDV) | - | Computer vision OR workflow orchestration (intraoperative) | Low. Different window, but uses orchestration language |
| Uncovr | 4 - New entrant | Seed, $7M (Index); founded 2025 | - | Operative documentation/coding from surgical video | Low. Adjacent only |
| Hoopcare | 4 - New entrant | Pre-seed, ~$2M (2022); Series A planned late 2026 | Baptist Health Florida pilot (Dec 2025) | AI preoperative evaluation | Medium. Most overlapping small entrant on pre-op readiness |
| VeriOp.ai | 4 - New entrant | Unknown | Unknown | AI pre-op clearance: "catches what cancels surgery, weeks early" | Unknown. Intelligence gap |
| Peritas AI | 4 - New entrant | Unknown | Unknown | "Agentic surgical platform" language similar to Sapo's | Unknown. Intelligence gap |
| Pluto Health + Help.AI ("Valume") | 4 - New entrant | Unknown | - | Preoperative readiness offering (announced Nov 2025) | Unknown. Early, minimal detail |

---

## Tier 1: Direct Threat

### Qventus
- **Stage / Funding:** Series D. $105M led by KKR (January 2025) with Bessemer, Northwestern Medicine, HonorHealth, and Allina Health participating. Lifetime funding: $200M.
- **Product:** Perioperative Care Coordination (PCC), launched January 2025. Markets "reduce 72-hour surgery and procedure cancellations by up to 40%," uses "Continuous Risk Determination," deploys AI assistants that make and receive voice calls and act on follow-ups within the EHR.
- **Customers (perioperative):** Northwestern Medicine, Banner Health, OhioHealth (expanded from inpatient in 2026), Allina Health, HonorHealth, Eisenhower Health.
- **Momentum:** Frost & Sullivan 2025 North American Leader in healthcare operations automation (announced January 2026). Debuted "AI Solution Factory" co-development model with Allina Health as inaugural client (December 2025). Reported 2025 results: 135K block release hours, 35K cases influenced, average 10X annualized ROI, one client citing 25% cancellation reduction within months of PCC deployment. Joined Oracle's enhanced partner program, expanding beyond Epic.
- **Structural limitation (Sapo's wedge):** PAT-nurse augmentation embedded within Epic/Oracle environments. Not a vendor-neutral, cross-team readiness-state layer.
- **Trigger to watch:** A large Series E or a launch of a vendor-neutral, non-PAT-anchored readiness control plane would compress Sapo's core wedge.

---

## Tier 2: Platform Incumbents

### Epic Systems
- **Threat profile:** Medium-term. Not shipping native perioperative orchestration yet.
- **AI roadmap:** Agent Factory unveiled at HIMSS 2026 (no-code agent build/orchestration platform, previewed, customer-timeline deployment). 150+ AI features in development for 2026. Three named agents live: Art (clinicians), Penny (revenue cycle), Emmie (patients). 85%+ of customers use some form of Epic AI.
- **Perioperative surface:** OpTime (OR management), OR Capacity AI reminders sent to surgeon offices weeks in advance, OR Marketplace for releasing/requesting OR time. PeriopMD listed on Epic Showroom for same-day cancellation reduction. All assistive/analytics-oriented; no continuous cross-team readiness engine shipped. Estimated 12 to 24 months from a generally available perioperative orchestration agent.
- **Displacement dynamics:** "Products You Can Replace with Epic" lists 300+ products. CureIS lawsuit (filed May 2025) documented Epic's pattern of pre-announcing roadmap capabilities to chill third-party purchases. Note: "Systems You Keep for Now" could not be verified as a real Epic artifact; it appears to be internal Sapo framing.
- **Trigger to watch:** If Epic ships a GA perioperative readiness/orchestration agent or names perioperative orchestration in "Products You Can Replace" (watch UGM 2026, HIMSS 2027), the independent-vendor path into Epic shops narrows to near zero.

### LeanTaaS (incl. Hospital IQ)
- **Stage / Funding:** Bain Capital-backed. Hospital IQ acquisition (January 2023) valued the combined company at over $1B.
- **Footprint:** 180+ US health systems, 4,500 operating rooms, 12,000 infusion chairs, ~18,000 inpatient beds.
- **Product:** iQueue platform; launched iQueue for Surgical Clinics (June 2025); sells "Perioperative Transformation as a Service." Claims roughly $200K per OR in annual margin impact.
- **Positioning:** Capacity/utilization analytics and block management. Analytics- and scheduling-led, not readiness orchestration.

### Oracle Health
- **Product:** Perioperative suite covering scheduling and anesthesia. Announced AI collaboration with Theator for "Surgery-to-Text" automated operative documentation (June 2026).
- **Positioning:** Documentation- and scheduling-centric, not readiness orchestration.
- **Ecosystem note:** Opmed.ai deployed at AtlantiCare on Oracle Cerner (January 2026) for predictive scheduling optimization. Qventus joined Oracle's partner program.

---

## Tier 3: Adjacent Smaller Players

### Pip Care
- **Stage / Funding:** Series A. $5M (October 2024; A1 Health Ventures, UPMC Enterprises). ~$13.1M total raised.
- **Positioning:** Patient-facing surgical prehabilitation and coaching. Not a cross-team control plane.

### Preop.ai (operated by MMF Systems)
- **Stage / Funding:** Not surfaced; operates under MMF Systems.
- **Positioning:** Preoperative documentation aggregation and routing that "sits between physician offices and the EHR," framed around procedural readiness and reducing delays and cancellations. Closest small-player analogue to Sapo's "alongside the EMR" framing, but document-centric rather than an orchestration engine.

---

## Tier 4: New Entrants (2025 to 2026)

### VitVio
- **Stage / Funding:** Seed. $8M oversubscribed (October 2025; Bek Ventures, LDV Capital).
- **Positioning:** Computer vision and ambient sensing that "orchestrates human workflows autonomously" in the OR. Targets "$50B in avoidable surgical inefficiency." Intraoperative focus, not the 72-hour pre-surgery window, but uses orchestration and autonomy language.

### Uncovr
- **Stage / Funding:** Seed. $7M (Index Ventures). Founded 2025.
- **Positioning:** AI operative documentation and coding from surgical video. Adjacent, not competitive on readiness.

### Hoopcare
- **Stage / Funding:** Pre-seed. ~$2M raised in 2022. Techstars AI Health and Mayo Clinic Platform Accelerate alumnus. Planning Series A in late 2026.
- **Customers:** 3-month AI preoperative evaluation pilot at Baptist Health Florida (launched December 2025).
- **Positioning:** The most directly overlapping small entrant on pre-op readiness evaluation.

### VeriOp.ai
- **Stage / Funding:** Unknown.
- **Positioning:** AI pre-op clearance and anesthesia review. Markets that it "catches what cancels surgery, weeks early."

### Peritas AI
- **Stage / Funding:** Unknown.
- **Positioning:** New entrant using "agentic surgical platform" language similar to Sapo's positioning. Surfaced in late-July 2026 analysis; no funding, stage, or customer details captured.

### Pluto Health + Help.AI ("Valume")
- **Stage / Funding:** Unknown.
- **Positioning:** Preoperative readiness offering announced November 2025. Early, minimal detail.

---

## Market Context

- **Category validation:** $4B to $12B national annual operational inefficiency framing validated against peer-reviewed literature (day-of-surgery cancellation rates of 4 to 10%, 60 to 85% avoidable, $5,000 to $8,000 per cancelled case, ~$37 per OR minute). A vendor claim of $27B to $40B (Bluesight, 12% cancellation rate) should be treated as an aggressive upper bound.
- **Funding climate:** H1 2026 digital health funding was $7.4B across 244 deals (Rock Health), but 45% of capital went to 20 megadeals. CB Insights reported Q2 2026 deal count down 36% quarter over quarter, with an early-stage median of $4.8M. Capital is concentrating in scaled, proven platforms.
- **Buyer signals:** HIMSS 2026 theme: the era of AI experimentation is over; proof is required. Frost & Sullivan named workflow orchestration the emergent theme and cited Qventus as demonstrating perioperative orchestration. Nearly two-thirds of health system executives seek co-development with trusted vendors, favoring incumbent "factory" models.
- **Window assessment (August 7, 2026):** Open but closing fast; a matter of months, not the full 12 to 18. No incumbent has shipped a GA vendor-neutral perioperative readiness control plane, but Qventus owns the messaging and capital is consolidating.

## Open Intelligence Gaps

- Peritas AI: funding, stage, customers, product depth.
- VeriOp.ai: funding, stage, customers.
- Preop.ai / MMF Systems: corporate structure, funding, deployment footprint.
- Refresh Qventus client list and any Series E signals before each investor conversation.
