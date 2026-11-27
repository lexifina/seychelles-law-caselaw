# Seychelles: court decisions in git

Decisions of the courts of Seychelles as the Judiciary of Seychelles publishes them on
[judiciary.sc](https://www.judiciary.sc/resources/court-decisions/): one Markdown file per decision, one commit per
decision dated noon (Indian/Mahe) on the day it was handed down, authored by the court.

| Folder | What it holds |
| --- | --- |
| `supreme-court/<year>/` | Supreme Court decisions (`[2026] SCSC 63` is `063-...md`) |
| `court-of-appeal/<year>/` | Court of Appeal decisions (SCCA) |
| `constitutional-court/<year>/` | Constitutional Court decisions (SCCC) |
| `data/` | `sources.csv` (every decision here, with its source URL), `excluded.csv` (protected cases left out), `held.csv` (decisions not yet taken, and why) |

The text is the publisher's own PDF text layer; no OCR is run, so scanned decisions are held. Protected cases are
left out: family, divorce, matrimonial, children, custody, adoption, maintenance and domestic violence matters,
suits between parties who share a surname, criminal cases against a party named only by initials, and any
decision whose first pages mention a sexual offence or the children and family statutes.

The court publishes recent decisions only (2025 and 2026 so far); older decisions are not on its site.

Companion to [lexifina/seychelles-law](https://github.com/lexifina/seychelles-law) (legislation).
