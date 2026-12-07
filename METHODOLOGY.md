# Methodology

How the counts in `data/` are made. Values below are for the 2026-12 snapshot.

## 1. Sources

- The public job-board endpoints of Greenhouse, Lever and Ashby, the applicant-tracking systems employers use to
  publish their own openings. No LinkedIn, no job aggregators, no recruitment agencies, and no boards that repost
  other employers' jobs.
- 1,631 employer boards were tracked on 7 December 2026.
- Boards are read about twice a day. The snapshot uses the crawl that finished on 7 December 2026 at 11:24 UTC.

## 2. Scope

- Tech and digital roles, decided from the title: engineering, data, product, design, security, IT and support,
  solutions and sales engineering, product marketing and growth, and technical support. Titles that are never tech
  work (translation, sales prospecting, mechanical engineering and similar) are left out.
- Places: the 27 EU countries, Norway, Iceland, Liechtenstein and Switzerland, plus roles remote within them.
  The United Kingdom is not included.

## 3. Deduplication

When an employer posts the same title in several places, it counts as one role that names each of those places.

## 4. What a snapshot counts

Roles open at the crawl before the export and first seen at least 48 hours earlier: the same view a free visitor
gets on firstseen.eu that day. Roles first seen in the last 48 hours are not counted.

## 5. Labels (all rule-based)

- **Language:** the posting is written in English and does not ask for another spoken language. Columns named
  `*_english` use this filter. Visa and remote counts use the site's default listing (postings written in English).
- **Visa sponsorship:** set only when the posting states that the employer sponsors a visa or work permit.
  Most postings say nothing either way.
- **Remote:** `remote_eu` when the posting is remote and names the EU, the EEA or places within them only;
  `europe_not_named` when it is remote and says only "Europe" (or similar) without countries. The two are never summed.
- **Country:** a role counts in every country it names (`by_country`, `by_country_family`). In
  `visa_employers.csv`, `countries` lists every country the employer's visa roles name; it is empty when they only
  say "Europe".
- **Role family:** from the title, as above.

## 6. Known limits

- The board list is weighted towards tech employers that use Greenhouse, Lever or Ashby. Employers on other
  systems, and most small companies, are missing.
- Labels come from fixed rules and can be wrong. No accuracy figure is published for this dataset.
- A crawl can start late; closed roles leave at the next crawl after they close.
- `visa_employers.csv` is concentrated: a few employers hold most of the roles.

## 7. Changes

| Month | Change |
|---|---|
| 2026-12 | First snapshot. |
