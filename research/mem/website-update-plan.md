# Website update plan

Status: waiting for approval, section by section. No page has been changed yet.
Branch: `jgb/peaceful-clarke-0yt5qf`. Last updated: 2026-12-26.

Each section stands alone and can be approved, changed, or dropped without the others. Section 9 (layout) holds the shared style; without it, the text changes still work in the current design.

`odissei-soda.nl`, `uu.nl`, `nwo.nl`, and `zonmw.nl` could not be opened from the working environment. Facts from those sites come from search results. Paper details come from OpenAlex.

Decided by Javier: title is Assistant Professor of Social Data Science; SoDa lead since 2026; PhD in Computational Political Economy; SoDa is the role to feature.

| # | Section | Approved |
|---|---|---|
| 1 | About | |
| 2 | Research page | |
| 3 | Project pages and grants | |
| 4 | Publications | |
| 5 | Teaching | |
| 6 | Apps | |
| 7 | CV | |
| 8 | Team | |
| 9 | Layout, all pages | |

## 1. About

**Now:** two title lines, three bullets, and a short history. SoDa appears only as an affiliation.

**Change:** first-person bio with SoDa first. Photo and contact details move to the right.

> **Hi, I'm Javier!**
>
> I'm an Assistant Professor of Social Data Science at Utrecht University, where I lead the [ODISSEI Social Data Science (SoDa) team](https://odissei-soda.nl/) in the Department of Methodology, Statistics and Data Science.
>
> SoDa is the data science team of [ODISSEI](https://odissei-data.nl/), the Dutch national research infrastructure for the social sciences. We are data scientists, statisticians, and research engineers who help social scientists use computational methods, through consultations, joint projects, fellowships, workshops, and open-source software such as [netCBS](https://github.com/sodascience/netCBS) and [WebSweep](https://doi.org/10.5281/zenodo.18980898).
>
> My own research asks how networks shape inequality, polarization, and economic power. I study ties between people, in families, schools, neighborhoods, and online, and ties between companies, through ownership chains and tax havens. I work with population registers, digital traces, and corporate records, combining network science, machine learning, and language models.
>
> I am especially interested in where prediction fails. When a model works for some groups and not for others, the gap shows where our theories need work. My [NWO Veni project](https://www.nwo.nl/en/projects/viveni231s148) (2025–2029) uses this idea to study upward mobility in the Netherlands.
>
> I also teach network science and digital trace data, and I am an Associate Member of the Centre for Complex Systems Studies.
>
> Before Utrecht, I was a postdoc at the University of Amsterdam and Charles University, and a data scientist at the Tax Justice Network. I hold a PhD in Computational Political Economy from the University of Amsterdam (CORPNET group), an MSc in Computer Science from the University of Vermont, and a BSc in Biotechnology from the University of León.
>
> For more, see my research, CV, or Google Scholar.

Also update the site description in `_config.yml` to match.

## 2. Research page

**Now:** six coloured tiles. No paper is visible without opening a project page.

**Change:** one page with three blocks.

1. An opening sentence: "I study how networks shape inequality, polarization, and economic power, using population registers, digital traces, and corporate records."
2. The four current lines as a plain list with years and these summaries:

| Line | Summary |
|---|---|
| Machine Learning in Social Science | What can prediction tell us about society? I compare how well models predict life outcomes across groups, and use the gaps to find where current theories fall short. |
| Networks, Inequality and Polarization | How do our ties shape who gets ahead and how we divide politically? I combine population-scale networks with survey and social media data to study mobility, voting, and polarization. |
| Taxation and Economic Crime | How do companies use ownership structures and jurisdictions to avoid tax or hide illicit money? I map corporate networks to estimate how much profit is shifted, where it goes, and who helps. |
| ODISSEI Social Data Science | How can social scientists make better use of registry and digital data? I lead the SoDa team, which works with researchers across the Netherlands on joint projects, open-source software, and training. |

3. The five most recent papers, with a link to all publications.

"Previous Projects" becomes "Earlier work" at the bottom, with its text unchanged.

## 3. Project pages and grants

**Now:** coloured boxes at the top, then grants, then papers. The SoDa page has no papers and calls you a team member.

**Change:** a "← Research" link, then story, papers, and funding. Each grant takes two lines.

**SoDa page, new text:**

> SoDa is the social data science team of ODISSEI, the Dutch national research infrastructure for the social sciences. We are data scientists, statisticians, and research engineers who help social scientists with computational research. I have led the team since 2026.
>
> Researchers at ODISSEI member organisations can come to us for a free consultation, a longer collaboration, or a [SoDa fellowship](https://odissei-soda.nl/fellowship/) of three to five months. We also publish [tutorials](https://odissei-soda.nl/tutorials/) and open-source software, and run [workshops](https://odissei-soda.nl/workshops/).

It then lists the LLM annotation tutorial, two papers on the PreFer fertility challenge, the benchmark paper, WebSweep, netCBS, and ArtScraper.

**Grants:**

| Grant | Now | Change |
|---|---|---|
| NWO Veni | 2024–2027 | 2025–2029, as [NWO lists it](https://www.nwo.nl/en/projects/viveni231s148) |
| NWO Embedded Lives | Short title | Full title: "Embedded Lives: Graph-Based Modeling of Population-Scale Life Courses". Dates not found, so 2025–2026 stays |
| ZonMw vaccination profiles | "BePrepared", 2024–2025 | Use the project's own title, "Modelling citizens' vaccination choice profiles for more targeted interventions". [ZonMw](https://projecten.zonmw.nl/nl/project/het-modelleren-van-vaccinatie-keuze-profielen-van-burgers-voor-doelgerichtere-interventies) dates it September 2024 to December 2025 and describes BePrepared as a related consortium. Shown as finished |
| ADS SIG grant | 2024–2025 | No change; nothing found online. Shown as finished |
| FSBS starter grant | 2024 | "2024–", because it funds a PhD that is still running. "Ozgur Togay PhD line" becomes "PhD project of Özgür Togay" |
| AMLC co-funding | "Elena", ongoing | Full name; nothing found online about dates |
| ODISSEI SoDa | "Team member" | Removed as a grant. The role moves to the text |

Not added: The Macroscope, NWO's EUR 16.7 million grant to ODISSEI and CLARIAH (2026–2036). No source names you or SoDa in it.

The story text on the other project pages stays as it is.

## 4. Publications

**Now:** 43 records. Several are out of date, nine recent ones are missing, and there is no full list.

**Change:** correct the records, and add one page at `/publications/`, grouped by year. Research and CV link to it; the menu does not change.

**Update five records:**

| Current entry | Change |
|---|---|
| Population-Scale Network Embeddings (arXiv 2025) | Published: *Scientific Reports* 2026, [10.1038/s41598-026-56690-4](https://doi.org/10.1038/s41598-026-56690-4) |
| Using LLMs for Text Annotation (OSF 2025) | Published: *Patterns* 2026, new title "Reproducible text annotation with large language models in the social sciences and humanities"; author order is now Fang, van Kesteren, Garcia-Bernardo, [10.1016/j.patter.2026.101729](https://doi.org/10.1016/j.patter.2026.101729) |
| Avoiding Overfitting in Variable-Order Markov Models (arXiv 2025) | Published: *Computational Economics* 2026, new title "DIVOP: A Cross-Validated Approach to Reducing Overfitting in Variable-Order Markov Models", [10.1007/s10614-026-11460-2](https://doi.org/10.1007/s10614-026-11460-2) |
| Did the Tax Cuts and Jobs Act… (NBER 2022) | Published: *IMF Economic Review* 2026, [10.1057/s41308-025-00299-6](https://doi.org/10.1057/s41308-025-00299-6) |
| Prediction Gaps as Pathways to Explanation (arXiv 2025) | Retitled on arXiv: "Beyond Parents? Prediction Gaps in University Completion Using Population-Scale Networks and Flexible Machine Learning" |

**Add nine recent records:**

| Paper | Venue | Page |
|---|---|---|
| Longobucco et al., Open for All, Fit for One: LLM-Embeddings of Procurement Eligibility Requirements as Ex-Ante Corruption Risk Signal | arXiv 2026, [2612.19432](https://doi.org/10.48550/arXiv.2612.19432) | Taxation |
| Candellone, Gerbrands, Shafiee Kamalabad, Garcia-Bernardo, Assessing the value of objective suspicious transactions in Dutch anti-money laundering investigations | *EPJ Data Science* 2026, [10.1140/epjds/s13688-026-00676-9](https://doi.org/10.1140/epjds/s13688-026-00676-9) | Taxation |
| Sivak et al., Births are difficult to predict even with rich survey and full-population register data | arXiv 2026, [2609.01194](https://doi.org/10.48550/arXiv.2609.01194) | ML, SoDa |
| Togay, Garcia-Bernardo, Kunneman, Giachanou, Large Language Models Unpack Complex Political Opinions through Target-Stance Extraction | PoliticalNLP workshop at LREC 2026, [10.63317/3ivad4jwtca2](https://doi.org/10.63317/3ivad4jwtca2) | Networks |
| Abreu et al., Predicting COVID-19 Vaccination Decision-Making Profiles Among Dutch Adults | *Studies in Health Technology and Informatics* 2026, [10.3233/shti260628](https://doi.org/10.3233/shti260628) | ML |
| Ali, Garcia-Bernardo, A Nationwide Study of the Effects of Parental Income and Education on Infant Health at Birth in The Netherlands | *International Journal for Population Data Science* 2026, [10.23889/ijpds.v11i5.3809](https://doi.org/10.23889/ijpds.v11i5.3809) | Networks or SoDa |
| Stausholm, Garcia-Bernardo, A Practical Guide to LinkedIn Advertising Reach Data for Social Science | MPIfG Discussion Paper 26/1, 2026, [10.17617/2.3706150](https://doi.org/10.17617/2.3706150) | Taxation |
| Walentek, Garcia-Bernardo, Computational Methods in International Political Economy | SocArXiv 2025, [10.31235/osf.io/863bu_v1](https://doi.org/10.31235/osf.io/863bu_v1) | ML |
| Garcia-Bernardo, Gerbrands, Koemans, WebSweep | Software 2026, [10.5281/zenodo.18980898](https://doi.org/10.5281/zenodo.18980898) | SoDa |

**Add four older records, to the full list only:**

- Garcia-Bernardo, Haberly, Janský, Palanský, Secchini, The indirect costs of corporate tax avoidance exacerbate cross-country inequality. WIDER 2022, [10.35188/unu-wider/2022/164-8](https://doi.org/10.35188/unu-wider/2022/164-8)
- Reurink, Garcia-Bernardo, Firm Claims. In *Capital Claims*, Routledge 2022, [10.4324/9781003218487-14](https://doi.org/10.4324/9781003218487-14)
- Millán-Narotzky, Garcia-Bernardo, Diakité, Meinzer, Tax Treaty Aggressiveness. ICTD 2021, [10.19088/ictd.2021.015](https://doi.org/10.19088/ictd.2021.015)
- Garcia-Bernardo, Dodds, Johnson, Quantitative patterns in drone wars. *Physica A* 2015, [10.1016/j.physa.2015.09.055](https://doi.org/10.1016/j.physa.2015.09.055)

**Fix errors:**

- Remove "States versus Corporations" (2017). The authors are Babić, Fichtner, and Heemskerk.
- "Institutional shareholding" (2023): add Guido Franco, change the venue to OECD Economics Department Working Papers, and link [10.1787/d398e5b4-en](https://doi.org/10.1787/d398e5b4-en).
- "The promise and perils of using big data" (2018): there are nine authors, not four, and Kevin Young is second.
- "Where is the global corporate elite?" (2016): published in *Sociologica*, not only on arXiv.
- "Uncovering the size of the illegal corporate service provider industry" (2022): link to [EPJ Data Science](https://doi.org/10.1140/epjds/s13688-022-00334-w) instead of arXiv.
- Spell names consistently: Janský, Tørsløv, Lüken, Özgür.

**Data file:** add a DOI and a date to each record so that recent papers sort themselves. Remove the unused `tags`, which include "High impact" labels that anyone can read in the repo.

## 5. Teaching

**Now:** four coloured tiles with "Click on the tiles below". Editions stop at 2024 or 2025.

**Change:** the same plain list as Research.

| Course | Years shown | Text |
|---|---|---|
| Network Science Summer School | 2022–2026 | A one-week introduction to network science, from describing networks to community detection, link prediction, and network inference, with practicals in Python and R. (Course director) |
| Digital Trace Data | 2023–2026 | How to collect, clean, and analyze digital trace data, with emphasis on measurement, ethics, and bias. |
| Processing Complex Data | None; "2.5 EC" instead | Hackathon-style course in which each group takes one type of complex data from raw source to a baseline model, and teaches it to the class. Links to <https://processingcomplexdata.github.io/> |
| Data Visualization Workshop | 2019–2025 | A hands-on day on designing clear, reproducible charts and using them to tell a story. |

- The summer school is not in the 2027 programme found by search; it is provisionally planned for 2028.
- The Digital Trace Data site shows a 2026/27 edition with you as a teacher.
- Processing Complex Data is in the second semester of the research master. No first year was found.

**Interactive apps:** one new paragraph linking to three apps and the Apps page.

**Other courses**, one line each: Applied Data Analysis and Visualisation (the catalogue name; 2023–2025), Network Science workshop at the SICSS-ODISSEI summer school (new; 2022–2023), Introduction to R, Web Scraping, Working with Data.

## 6. Apps

**Now:** a grid of 12 screenshots in two groups. This works well.

**Change:**

- Order the network apps as you would teach them: Intro to Networks, Network Algebra, Community Detection, Node Embeddings, Schelling.
- Remove the "Repo: marimo_…" line, which looks like a link but is not one.
- Shrink the screenshots. Five are 470–650 KB each, and one is 3840 px wide.

## 7. CV

**Now:** no SoDa role, and no teaching or publications.

**Change:**

- New first entry: "Lead, ODISSEI Social Data Science (SoDa) team, 2026–Present".
- "Assistant Professor in Methodology & Statistics" becomes "Assistant Professor of Social Data Science", with the department's current name.
- "PhD Candidate, PhD in Computational Political Science" becomes "PhD in Computational Political Economy".
- Grants: use the full titles from section 3. No grants or awards from 2026 were found.
- New Teaching section: the four main courses with years.
- New Selected Publications section, eight papers:
  1. Reproducible text annotation with LLMs (*Patterns*, 2026)
  2. Population-scale network embeddings (*Scientific Reports*, 2026)
  3. Did the Tax Cuts and Jobs Act Reduce Profit Shifting? (*IMF Economic Review*, 2026)
  4. Negative ties highlight hidden extremes (*Network Science*, 2025)
  5. Profit shifting of multinational corporations worldwide (*World Development*, 2024)
  6. Multinational corporations and tax havens (*International Tax and Public Finance*, 2021)
  7. Uncovering offshore financial centers (*Scientific Reports*, 2017)
  8. Hidden power of the Big Three? (*Business and Politics*, 2017)
- Remove the boxes around sections. Keep the Overleaf link, renamed "Full CV".

## 8. Team

**Now:** photo cards that repeat the project list. On phones they stay in two narrow columns.

**Change:** a list with photos, and one line at the top linking to the full SoDa team. Your own card goes.

| Person | Change | Source |
|---|---|---|
| Taymara C. Abreu | Postdoctoral Researcher becomes "Data Scientist & Operations Manager, SoDa" | SoDa team page |
| Elena Candellone | Still PhD candidate, 2022–. Add Daniel Oberski as co-supervisor, and add financial crime networks to the topic | UU staff page |
| Özgür Togay | Still PhD candidate. Correct the spelling of the name | 2026 paper |
| Christine Hedde-von Westernhagen | Add "Now PhD candidate at Eindhoven University of Technology" | TU/e page |
| Andrea Longobucco | Stay under Former. Add "Now PhD candidate at Utrecht University School of Economics", and delete the commented-out second entry. UU lists other supervisors | UU project page |
| Everyone else | No change | |

Other Supervision stays as it is. Nothing was found for 2026.

## 9. Layout, all pages

**Now:** ten band colours, card shadows, hover hints, and lines about 1,000 px wide.

**Change:** one stylesheet, no framework, no new dependencies.

1. Fix phone margins. Text now touches the edge of the screen.
2. Use one accent colour and thin lines. Remove the bands, shadows, and hover hints.
3. Use an 880 px page, with text up to about 700 px wide.
4. Keep the theme button on the menu row on phones.
5. Follow the visitor's light or dark setting.
6. Host the current fonts on the site instead of loading them from Google.
7. Point the header's SoDa link to `odissei-soda.nl` instead of `www.odissei-soda.com`.
8. Stop publishing `Gemfile` and `scripts/` on the site.

The menu keeps its six items.

## After approval

Build the approved sections on the branch, one commit per section. Then update `README.md`, run `scripts/validate_publications.py`, and check every page on desktop and phone, in light and dark.
