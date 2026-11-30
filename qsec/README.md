# QSec workshop pages

The workshop is served at `/qsec/` using the original QSec AcademicPages theme,
independently of the lab website's Bootstrap theme.

Dates, organizers, navigation, and the submission URL are maintained in
`_data/qsec.yml`. Set `submission_url` when the new submission site is available.
The imported CFP retains the workshop's 12/6/3-page limits. The event year is
provisionally 2027, matching the March 22 NDSS workshop date.

Theme Sass lives in `_sass/qsec/`; its entry point is
`qsec/assets/css/main.scss`. The theme scripts, fonts, and favicons are copied
from the original site. The original HTML structure is retained in
`_layouts/qsec.html` and `_includes/qsec/`, with paths and site metadata adapted
for this repository. The main lab styles and scripts are not loaded on QSec
pages.

Source: https://github.com/KhwarizmiLab/ACM-QSec, commit
`32df3f0863544c68d4cce14427407e932446499d`. Its MIT license is retained in
`qsec/LICENSE`. That repository is unchanged and retains the 2025 event.

The NDSS logo is sourced from the official NDSS website:
https://www.ndss-symposium.org/wp-content/themes/ndss2/resources/assets/images/NDSS-Logo-120x37.svg
and https://www.ndss-symposium.org/wp-content/uploads/NDSS_Logo_2027.png.
Only the logo artwork switches between the two original theme modes;
`qsec/assets/css/logo.css` leaves the imported theme stylesheet unchanged.

Formatting guidance:
https://www.ndss-symposium.org/ndss2027/submissions/templates/
