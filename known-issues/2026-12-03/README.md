# Known issues: 2026-12-03

Live site test of https://srinipusuluri.github.io/AIWorld/, run 2026-12-03 09:23 with Playwright and headless Google Chrome (desktop 1440px, mobile 390px). The run tested the published site and does not cover later unpublished changes.

Full report with screenshots: [report.html](report.html) (download and open in a browser).

| Result | Count |
|---|---|
| Failures | 2 |
| Browser checks passed | 241 of 242 |
| Unique link addresses loaded | 752 of 766 |
| Links not verifiable | 13 |
| JavaScript errors captured | 0 |

## 1. "Report a portal bug" form requires a Google sign-in

Affects the footer link and the floating 🐞 button. A signed-out visitor gets the Google sign-in page (HTTP 401 on a direct request), so anyone without a Google account cannot report a bug. The "Join updates" form opens without sign-in.

Form: https://docs.google.com/forms/d/e/1FAIpQLSflSKEsGiU8q5PspEzbJUZDIEfTdPLJxF7JTALF4K-ns-QdTw/viewform

Suggested fix: in the form's settings, turn off options that require sign-in, such as "Limit to 1 response", restriction to an organisation, or file-upload questions. Skip this if sign-in is intentional.

## 2. Certificates page scrolls sideways on phones

On a 390px screen the page is 508px wide, so the certificate and form fields are cut off. The signature row cannot wrap and widens its column.

Suggested fix, added at the end of the style block (tried in the test browser, where page width became 390px; not applied to the site):

```css
@media(max-width:600px){
 .split,.split.even{grid-template-columns:minmax(0,1fr)}
 .cert .sig{flex-wrap:wrap;gap:48px 12px}
 .cert .sig div{min-width:130px}
}
```

## Links to check by hand

13 links could not be verified, including pages on oreilly.com, indeed.com, linkedin.com, mitpress.mit.edu and osha.gov that refused the automated visit. This does not show that they are broken. The full list is in the report.

## Not covered

Failing exam scores, content accuracy, accessibility, performance, Safari, Firefox and analytics event delivery (PostHog was blocked during the run).
