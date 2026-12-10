# EU tech jobs: open data from employers' own job boards

Monthly counts of open tech and digital roles in the EU, the EEA and Switzerland, read from the public
Greenhouse, Lever and Ashby job boards of 1,600+ employers. Built by [FirstSeen](https://firstseen.eu/?utm_source=github&utm_medium=dataset&utm_campaign=open-data),
which lists those roles with the date each was first seen.

Latest snapshot: 2026-12 (data as of the crawl of 7 December 2026, 11:24 UTC).

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25072565.svg)](https://doi.org/10.5281/zenodo.25072565)

## What is in it

| File | What it counts |
|---|---|
| `data/latest/by_country.csv` | Open English-language tech roles per country, and how many state visa sponsorship |
| `data/latest/by_country_family.csv` | English-language roles per country, split by role family (engineering, data, product, design, security...) |
| `data/latest/visa_employers.csv` | Employers whose own postings state visa sponsorship, with the number of such roles and the countries they name |
| `data/latest/remote_split.csv` | Roles remote within the EU, and roles that only say "Europe" |
| `data/latest/summary.json` | Totals for the snapshot (also as `summary.csv`, one row) |

Each month gets its own folder under `data/` (`data/2026-12/`) and is never edited afterwards. `data/latest/` is a copy of
the newest month, so its URLs stay stable, for example
`https://raw.githubusercontent.com/crissidea/eu-tech-jobs-data/main/data/latest/by_country.csv`.

## A few numbers from the first snapshot (7 December 2026)

- 8,526 open English-language tech roles from 1,361 employers, read from 1,631 employer boards.
- 228 roles from 47 employers state visa sponsorship in the posting.
- 101 roles are remote within the EU; 343 more say "Europe" without naming countries.
- Germany has the most English-language roles (1,884), then France (1,096), Poland (1,025), Spain (973) and the Netherlands (817).
- Germany also has the most roles stating visa sponsorship (97), then France and the Netherlands (42 each).

## How to read it

- "Visa sponsorship" means the posting itself says the employer sponsors. Most postings say nothing, so a
  missing company does not mean it never sponsors.
- "English-language" means the posting is written in English and asks for no other spoken language. It says nothing
  about the office language.
- A role that names several countries counts once in each, so country rows add up to more than the total.
- Family cells under 3 are written `<3`.
- Tech and digital roles only. The UK is not included. Not every employer in Europe: the board list is
  weighted towards tech companies that use these three systems.
- Labels come from fixed rules, not from people reading each posting, and can be wrong.

Full method: [METHODOLOGY.md](METHODOLOGY.md).

## Use it

[CC BY 4.0](LICENSE). Credit "FirstSeen (firstseen.eu)" with a link. To cite the dataset, use its DOI: [10.5281/zenodo.25072565](https://doi.org/10.5281/zenodo.25072565) (all versions; archived on Zenodo). Questions or corrections: hello@crissidea.com.

The dataset holds counts and employer names only: no job titles, descriptions, posting links or personal data.
