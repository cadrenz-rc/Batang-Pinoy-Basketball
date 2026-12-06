BPBL SEASON 9 CHAMPIONSHIP UPDATE — DECEMBER 12, 2026

Upload finals.html, bpbl-finals-dec12.webp and bpbl-finals-update.js to the repository root (same folder as index.html).
The standalone page is available at https://bpblhub.com/finals.html after deployment.
To integrate the same content into the homepage and Playoff Centre, edit index.html on GitHub and insert this one line immediately before </body>:
<script defer src="bpbl-finals-update.js?v=20261206"></script>
Commit changes. No existing files need to be deleted. Do not replace index.html with finals.html.
The update retains regular-season standings, aggregate statistics, original bracket posters, existing November 28 results and iTala promotions. The new semifinal results are separate from regular-season leaderboards. The championship venue was not supplied; no venue is assumed. No championship scores are invented.
Source: provided iTala PDF and December 12 poster. All eight team stat totals were checked against the player rows and official scores. The integration script was written for the current repository structure but was not tested against the complete site in a browser.
