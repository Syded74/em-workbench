# E/M Workbench — Evidence-first decision support (2026 reference scope)

A client-only educational E/M workflow for recognizing the **Problem → Data → Risk → Overall MDM → Encounter → Time → CPT** reasoning chain. No dependencies or backend. Run directly in a browser or host via GitHub Pages. Everything is bundled in `index.html` with no external dependencies.


## Accuracy and evidence update (v2.2)

- **Problem severity:** Extra, criterion-specific confirmation is required for Moderate problems with uncertain prognosis/systemic or complicated findings and High problems involving severe exacerbation or threats to life/bodily function. Numerical abnormalities or imaging alone must not be used to infer severity.
- **Data:** The overlapping BMP/CMP pair is automatically treated as one unique test. Orders and results of one unique test are counted once. User-entered additional test counts require explicit confirmation that tests are distinct and non-overlapping; the application cannot inspect a chart or independently validate arbitrary CPT combinations.
- **Risk:** Each selected management decision requires chart confirmation. Prescription drug management, significant SDOH effects, surgery risk factors, decisions regarding hospitalization, toxicity monitoring, and parenteral controlled drugs have additional criterion-specific verification prompts.
- **No automatic clinical verification:** Checked boxes represent *the user's assertion* after examining authorized chart documentation. The tool cannot validate the medical record or prove that a selection qualifies. No PHI should be entered.
- **Review and tests:** Both embedded scripts were syntax-checked and focused calculation assertions exercised the two-of-three rule, Data categories, overlapping tests, key time thresholds, and blocked/unblocked clinical evidence scenarios. These are not exhaustive clinical or billing certification tests.

## What changed in the evidence-first release

- **Evidence gating:** Each addressed problem and management risk must be explicitly verified against the clinician's documentation. Data counting asks for confirmation that sources, unique tests and qualifying interpretation/discussion satisfy the rules. Without those verifications, MDM-supported codes are withheld.
- **Rule engine:** The self-contained `index.html` embeds a separate pure calculation section that contains functions for problems, Data categories, overall two-of-three MDM, code selection by qualifying time, Medicare same-day admission/discharge and critical-care intervals.
- **Date scope:** Only services dated within **calendar year 2026** are supported by the embedded educational references. Other service years are deliberately blocked rather than incorrectly extrapolated.
- **Same-day admission/discharge:** Requires both documented services and Medicare stay duration of 8 to less than 24 hours; time spent in hospital must not be confused with clinician E/M time. Other payer guidance is not automatically assumed.
- **Time documentation:** Time-based results require explicit confirmation that time was documented and qualifying.
- **No PHI:** Use only generic criterion selections, not actual chart excerpts, names, dates of birth, IDs or other patient details. Copies contain generic selections only. Do not paste real patient narratives into the app.

## Test

The revision was tested locally with **47 rule-engine assertions** covering MDM rules, time thresholds, Medicare same-day eligibility and critical-care timing. A Chromium smoke test also checked evidence gating, code output, date blocking and JavaScript errors. The developer test harness is not included in the public single-file release.

## Sources and limitations

- [AMA — CPT Evaluation & Management guidance](https://www.ama-assn.org/practice-management/cpt/cpt-evaluation-and-management)
- [AMA — E/M revisions FAQ (updated 2026)](https://www.ama-assn.org/practice-management/cpt/cpt-evaluation-and-management-em-revisions-faqs)
- [CMS — Evaluation and Management Services, MLN006764, May 2026](https://www.cms.gov/files/document/mln006764-evaluation-management-services.pdf)
- [AAFP — Time and MDM levels](https://www.aafp.org/practice-operations/billing-and-coding/evaluation-management/time-and-medical-decision-making-levels-evaluation-and-management)

The reference descriptions are educational paraphrases, **not a substitute for the licensed CPT book, authoritative interpretation, payer policy, or review of individual documentation**. This application cannot independently verify external medical records. A checked confirmation means only that the *user* attests to having checked the source chart. More complex services, modifiers, add-ons, prolonged services, other payers, and code years beyond 2026 require separate review. Never use this prototype for automatic claim submission.

## Privacy

The app uses local browser calculations, no tracking or network API, no uploads, and no persistent storage. Do **not** enter protected health information. Hosting on GitHub Pages does not itself make an application HIPAA-compliant. Follow organizational restrictions when using any third-party website alongside real medical records.

## Maintainer

Syded74