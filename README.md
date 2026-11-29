# ATSAlign Keyword Matcher

Client-side resume and job-description keyword matcher that calculates rule-based ATS alignment scores, highlights missing technical terms, and exports structured gap-analysis spreadsheets.

**Live App:** [https://atsalign.vercel.app/](https://atsalign.vercel.app/)

## Key Features
- **Split-Screen Comparison:** Compare any target job description against pasted resume text or imported `.txt` / `.md` files locally in the browser.
- **Weighted Technical Scoring:** Prioritizes domain-specific technical skills, tools, and frameworks (2x weight toggle) alongside general role terms.
- **Actionable Gap Breakdown:** Separates missing high-priority keywords from matched resume terms and computes an overall alignment percentage.
- **Excel Gap Report Export:** Generates a downloadable `ats_keyword_gap_report.xlsx` file listing every keyword, match status, priority type, and frequency.

## Tech Stack
- HTML5, Tailwind CSS, JavaScript
- SheetJS (`xlsx` v0.18.5)
- Static deployment on Vercel