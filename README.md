# MDM Workbench

Static E/M medical decision-making worksheet. No build step, runtime dependencies, backend, or external API.

## GitHub Pages

The site is served from the repository root. Open https://syded74.github.io/em-workbench/ after GitHub Pages deploys the latest main branch.

## Files

- `index.html` — application structure and privacy notice.
- `styles.css` — responsive styling with system-font fallbacks.
- `app.js` — guided workflow, calculation logic and coding references.

The user-supplied archive also included bundled font files. This deployment uses system fonts instead of bundling those binary assets; all functional source modules and the overall design are included.

## Usage

Start with Problem, proceed to Data and Risk, review Overall MDM, then select the Encounter, Time and CPT result. Use Guided mode for chart navigation help or Quick mode for concise entry.

## Privacy and coding limitations

**Do not enter, paste or store PHI or real patient identifiers.** This educational application is not approved as a HIPAA-compliant medical records system. It has no upload, tracking, backend, or persistent storage. Use generic findings and fictional practice reports only, and follow employer policies.

**Educational prototype, not a certified coding or claims-submission system.** Check the applicable CPT edition, CMS guidance, payer policies, documentation and medical necessity. The rules have not undergone independent clinical coding validation.
