BIRD 2026-2035 - PR files (branch: editorial-consistency-prelims-refresh)
=========================================================================

This zip contains the 19 changed/new files at their exact repository paths,
in the exact production-ready state that passes the full CI suite
(chrome check, figure check, compile check, knowledge base, inline JS,
turbo lint + build all verified green; typecheck carries one pre-existing
TS2367 on main in MELDashboard.tsx, unrelated to these changes).

Upload: drag this zip's CONTENTS (the folders/files as-is) onto
github.com/asilvainnovations/BIRD-2026-2035 -> "Add file" -> "Upload files".
GitHub preserves the folder structure when dragging the extracted files.
Commit message suggestion:
  "Editorial consistency pass, preliminary-pages refresh, and Vercel CI setup"

IMPORTANT: delete the file below if it still exists in main (duplicate removed):
  public/report/integrated-report-updated.html
(GitHub web upload cannot delete files; use the file's page -> ... -> Delete.)

Contents:
- Commit 241c0d2 (editorial pass): public/report/Chapter1-7.html,
  Indexes.html, integrated.html, integrated-report.html,
  strategic-dashboard.html, executive-summary.html (unchanged, not included),
  public/sitemap.xml, scripts/site-chrome/apply.py,
  src/data/bird/corpus.json; DELETED: public/report/integrated-report-updated.html
- Commit b36b07a (Vercel CI): turbo.json, package.json, package-lock.json,
  .gitignore

PR_BODY.md (in this zip) is the paste-ready description for the PR.
