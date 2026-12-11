# Maintaining the publication lists

The Chinese homepage `/`, English homepage `/en/`, and `/publications/` share `_data/publications.yml` and the
`publication-list.html` / `publication-citation.html` includes. The existing
`_publications/` detail pages and their URLs remain available.

The two homepage biographies are maintained in `_pages/about.md` and
`_pages/about-en.md`; update both when personal information changes. Both use the
same homepage paper selection, author order, correspondence metadata, and links.
Publication titles remain in their original language. The `lang` front matter
controls the language of correspondence notes; language navigation and alternate
links connect the two homepages.

Research questions and representative projects are maintained bilingually in
`_data/research.yml`. Each question and project links to existing bibliography
records by `source_id`; `_includes/research-paper-links.html` resolves titles,
years, acceptance/preprint labels and URLs from the shared publication data.
The project pages at `/projects/` and `/en/projects/` use the same project records.
Keep completed findings distinct from future research questions when updating
descriptions. Recruitment copy lives in the two homepage files.

Template demonstration pages and assets remain in the repository but are
excluded from Jekyll output in `_config.yml`. The sitemap lists only the active
pages and real publication detail pages. Do not re-enable template CV, teaching,
blog or portfolio content without replacing its examples with verified content.

## Update the bibliography

1. Update `files/publications.bib` with the verified BibTeX records. The initial
   DBLP records came from `10769.bib`; the two MIT Sloan Management Review
   articles were supplemented from the publisher.
2. Update `files/corresponding_authors.yml` from explicit corresponding-author
   statements in the paper or publisher's author information (see below).
3. Install the generator dependencies if needed: `python -m pip install pybtex PyYAML`.
4. From the repository root, run `python scripts/generate_publications.py`.
5. Review the generated `_data/publications.yml`, especially the author order,
   publication year, venue, page range or article identifier, and access URL.
6. Build the site with `bundle exec jekyll build` in a configured Ruby/Jekyll
   environment.

Run `python scripts/generate_publications.py --check` to verify that the checked-in
YAML matches both source files without rewriting it.

Python 3.10+ is needed only to regenerate the bibliography. GitHub Pages reads the
checked-in YAML using standard Liquid includes; no citation plugin is required.
The old TSV generator does not update these shared lists.

## Formatting and selection

Entries use the Chicago 18th edition notes-and-bibliography format: the first
author's name is inverted; titles are quoted; publication titles are italicized;
available volume, issue, year, and pages are included. At the site owner's
request, every author is listed in the original author order, including papers
with more than six authors. This overrides Chicago's author-list abbreviation
convention; long proceedings-editor lists may still use "et al." Each entry
ends with an **Access link** to its DOI or publisher page.

The website groups entries by descending year, with alphabetical author order
within each year. This is a portfolio arrangement of Chicago-formatted entries.
The homepage displays all 16 papers from `黄科满论文清单.xlsx`, sheet
`论文发表`, regardless of the representative-work flags in column K
(updated December 11, 2026, including the accepted AAAI 2027 InquiryDx paper), plus the four published papers from 2023 and 2024
already listed in Publications (added at the owner's request on December 11, 2026).
The homepage therefore displays 20 papers. The generator's `SELECTED` set controls homepage
membership and does not mean the workbook's representative-work designation.
The full Publications page retains the historical bibliography and incorporates
additions and updates from that workbook; it is not limited to its 16 paper rows.
Selection and explicit preprint aliases are maintained in the generator. Published versions replace their
matching preprints in these lists; works available only as preprints are labeled
separately. Accepted papers use `pubstate = {accepted}` and are explicitly labeled
as accepted for publication. They may omit `url` until a public article link is
available; such entries do not display an empty Access link. Bibliographic source
records are retained for provenance.

## Corresponding authors

Both lists use the same verified correspondence metadata. A superscript `*`
follows each verified corresponding author's name, including coauthors. The
legend explains the symbol. Papers without a verified designation carry a
short status note, in Chinese on the homepage and English on Publications.

`files/corresponding_authors.yml` is keyed by the exact BibTeX record ID. Each
record has `status`, `authors`, `sources` (URLs), and a short evidence `note`.

- `verified`: the paper, publisher, or an explicit author confirmation identifies
  the corresponding author(s). `authors` contains their full names in natural
  order, matching the bibliography exactly; at least one source URL is required.
  For author confirmations, record the confirmation and date in `note`; the URL
  identifies the paper and does not imply a publisher-verified designation.
- `not_designated`: the inspected original does not designate a corresponding
  author. Keep `authors` empty. This is common for management magazine articles.
- `unverified`: an explicit designation could not be confirmed from accessible
  sources. Keep `authors` empty and document the attempted source or limitation.

Do not infer correspondence from author position, affiliation, an email address
alone, or the website owner's identity. A missing record defaults to
`unverified`. The generator rejects unknown publication IDs, invalid statuses,
duplicate names, and corresponding authors absent from the author list. Sources
may include an author-hosted copy of the published paper or a clearly identified
reproduction when the publisher's full text is inaccessible; the evidence note
records that distinction. Preserve unresolved statuses until explicit evidence
or an author-confirmed correction is available.

Sources:

- [Chicago citation quick guide](https://www.chicagomanualofstyle.org/tools_citationguide/citation-guide-1.html)
- [Casting the Dark Web in a New Light](https://sloanreview.mit.edu/article/casting-the-dark-web-in-a-new-light/)
- [Design for Cybersecurity from the Start](https://sloanreview.mit.edu/article/design-for-cybersecurity-from-the-start/)

The Sloan entries cite the print editions: [Fall 2019, volume 61, issue 1](https://sloanreview.mit.edu/issue/2019-fall/) and [Winter 2022, volume 63, issue 2](https://sloanreview.mit.edu/issue/2022-winter/). Print pagination was cross-checked against the [ZBW catalog for Casting](https://www.econbiz.de/10012107499) and the [ZBW catalog for Design](https://www.econbiz.de/10012821970).
