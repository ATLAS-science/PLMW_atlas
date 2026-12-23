# PLMW Authors Atlas

**Open the atlas: https://atlas-science.github.io/PLMW_atlas/**

A map of the people of **PLMW, the Programming Languages Mentoring Workshop**: a workshop where students learn how to become researchers in programming languages.

- Every circle is a person who took part in PLMW.
- The programme has talks only, no written papers, so a line joins people who organized the workshop or gave a talk together.

Click a circle to see what the person did at PLMW.
Type a name or a word of a title in the search box.

## Where it was held

PLMW has its own organizers. It meets with PLDI every year since 2016. Other meetings of the same name, with committees of their own, are held with POPL, ICFP and SPLASH.

| Host | Conference | Years in this atlas |
|---|---|---|
| PLDI | The ACM SIGPLAN Conference on Programming Language Design and Implementation | 2016, 2017, 2018, 2019, 2020, 2021, 2022, 2023, 2024, 2025, 2026 |

## Where the data come from

- The programmes come from the pages of the workshop (their addresses are in data/sources/editions.tsv). Each file in `data/programs/` names its source.
- The people are matched with [dblp](https://dblp.org/), which gives every author an id of their own. A name that
  fits no single person in dblp is written as printed.
- **Not complete yet**: the meetings held with POPL, ICFP and SPLASH.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, page |
| `data/sources/items.tsv` | one row per paper or talk: year, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each year, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
