# Website update plan

Status: plan only. No page has been changed yet.
Branch: `jgb/peaceful-clarke-0yt5qf`. Last updated: 2026-12-26.

Facts marked **[you]** need Javier's answer. Everything else was checked against the repo, OpenAlex, or web search results. `odissei-soda.nl` and `uu.nl` could not be opened from the working environment, so claims about them come from search results.

## Summary

| Section | Main problem | Main change |
|---|---|---|
| About | Three bullets; SoDa role is out of date | First-person bio, SoDa lead in the first sentence |
| Research | Six coloured tiles, no papers visible | Plain list of lines, then recent papers |
| Project pages | Five preprints since published or retitled; 2026 papers missing | Update records, put papers before grants |
| Teaching | Editions stop at 2024; one course has no link | Same plain list, current years, link to apps |
| Apps | Fine; not linked from Teaching | Small fixes only |
| CV | No SoDa lead role; no teaching or papers | Add role, fix PhD title, add PDF |
| Team | Two columns squeezed onto phones | Fix layout, confirm people |
| All pages | Text touches the screen edge on phones | Fix spacing, narrower text, local fonts |

## 1. About

Replace the title lines and bullets with a short first-person bio. The photo and contact details move to the right.

Draft:

> **Hi, I'm Javier!**
>
> I'm an Assistant Professor of Social Data Science at Utrecht University, where I lead the [ODISSEI Social Data Science (SoDa) team](https://odissei-soda.nl/) in the Department of Methodology, Statistics and Data Science.
>
> My research asks how networks shape inequality, polarization, and economic power. I study the ties between people, in families, schools, neighborhoods, and online, and the ties between companies, through ownership chains and tax havens.
>
> I work with population registers, digital traces, and corporate records, combining network science, machine learning, and language models. I am especially interested in where prediction fails: when a model works for some groups and not for others, the gap shows where our theories need work. My NWO Veni project uses this idea to study upward mobility in the Netherlands.
>
> At SoDa, we help social scientists use computational methods. We join research projects, build open-source software such as [netCBS](https://github.com/sodascience/netCBS) and [WebSweep](https://doi.org/10.5281/zenodo.18980898), and teach workshops. I also direct the [Network Science summer school](https://net-science.github.io/) and am an Associate Member of the Centre for Complex Systems Studies.
>
> Before Utrecht, I was a postdoc at the University of Amsterdam and Charles University, and a data scientist at the Tax Justice Network. I hold a PhD from the University of Amsterdam (CORPNET group), an MSc in Computer Science from the University of Vermont, and a BSc in Biotechnology from the University of León.
>
> For more, see my research, CV, or Google Scholar.

To check:

- **[you]** Title. The site uses both "Assistant Professor, Social Data Science" (Team) and "Assistant Professor in Methodology & Statistics" (CV). The draft uses the first.
- **[you]** Committees, boards, or other roles to add. Robert's bio has a full paragraph of these; the repo lists none for you beyond CCSS.
- The department is now called "Methodology, Statistics and Data Science". The site still says "Methodology and Statistics".
- Update `description` in `_config.yml` to match the new bio.

## 2. Research

### Research page

- Replace the six coloured tiles with a plain list: title, years, and a two-sentence summary that opens with the question.
- Drop "Explore the tiles below" and the hover hint "click for more info".
- Add "Recent papers" (five or six) below the current lines. At the moment a visitor must open a project page to see any paper.
- Add an "All publications" page at `/publications/`, grouped by year and built from `_data/publications.yml`. It is linked from Research, not from the menu.
- Rename "Previous Projects" to "Earlier work" and move it to the bottom.

Shorter summaries:

| Line | Draft summary |
|---|---|
| Machine Learning in Social Science | What can prediction tell us about society? I compare how well models predict life outcomes across groups, and use the gaps to find where current theories fall short. |
| Networks, Inequality and Polarization | How do our ties shape who gets ahead and how we divide politically? I combine population-scale networks with survey and social media data to study mobility, voting, and polarization. |
| Taxation and Economic Crime | How do companies use ownership structures and jurisdictions to avoid tax or hide illicit money? I map corporate networks to estimate how much profit is shifted, where it goes, and who helps. |
| ODISSEI Social Data Science | How can social scientists make better use of registry and digital data? I lead the SoDa team, which works with researchers across the Netherlands on joint projects, open-source software, and training. |

### Project pages

- Replace the row of coloured boxes with a "← Research" link.
- Order: story, papers, funding. Grants now push the papers below the fold.
- Show each grant on two lines. The Veni and ZonMw grants appear on two pages with different descriptions; keep one description of each.
- **ODISSEI SoDa** needs the most work: your role reads "Team member", and there are no papers or software. Change the role to team lead, and list netCBS, WebSweep, ArtScraper, the LLM annotation tutorial, and PreFer.
- **Taxation:** the AMLC grant text says "PhD research (Elena)". Use the full name and add the 2026 EPJ Data Science paper.
- **[you]** Several grants have end dates in 2024 or 2025 (ZonMw, ADS SIG, FSBS). Finished or extended?
- **[you]** In November 2025, NWO awarded ODISSEI EUR 16 million. Is SoDa funded from it, and should the page say so?

### Publications to update

| Current entry | Change |
|---|---|
| Population-Scale Network Embeddings (arXiv 2025) | Published: *Scientific Reports* 2026, [10.1038/s41598-026-56690-4](https://doi.org/10.1038/s41598-026-56690-4) |
| Using LLMs for Text Annotation (OSF 2025) | Published: *Patterns* 2026, new title "Reproducible text annotation with large language models in the social sciences and humanities"; author order is now Fang, van Kesteren, Garcia-Bernardo, [10.1016/j.patter.2026.101729](https://doi.org/10.1016/j.patter.2026.101729) |
| Avoiding Overfitting in Variable-Order Markov Models (arXiv 2025) | Published: *Computational Economics* 2026, new title "DIVOP: A Cross-Validated Approach to Reducing Overfitting in Variable-Order Markov Models", [10.1007/s10614-026-11460-2](https://doi.org/10.1007/s10614-026-11460-2) |
| Did the Tax Cuts and Jobs Act… (NBER 2022) | Published: *IMF Economic Review* 2026, [10.1057/s41308-025-00299-6](https://doi.org/10.1057/s41308-025-00299-6) |
| Prediction Gaps as Pathways to Explanation (arXiv 2025) | Retitled on arXiv: "Beyond Parents? Prediction Gaps in University Completion Using Population-Scale Networks and Flexible Machine Learning" |

### Publications to add

| Paper | Venue | Page |
|---|---|---|
| Longobucco et al., Open for All, Fit for One: LLM-Embeddings of Procurement Eligibility Requirements as Ex-Ante Corruption Risk Signal | arXiv 2026, [2612.19432](https://doi.org/10.48550/arXiv.2612.19432) | Taxation |
| Candellone, Gerbrands, Shafiee Kamalabad, Garcia-Bernardo, Assessing the value of objective suspicious transactions in Dutch anti-money laundering investigations | *EPJ Data Science* 2026, [10.1140/epjds/s13688-026-00676-9](https://doi.org/10.1140/epjds/s13688-026-00676-9) | Taxation |
| Sivak et al., Births are difficult to predict even with rich survey and full-population register data | arXiv 2026, [2609.01194](https://doi.org/10.48550/arXiv.2609.01194) | ML, SoDa |
| Togay, Garcia-Bernardo, Kunneman, Giachanou, Large Language Models Unpack Complex Political Opinions through Target-Stance Extraction | PoliticalNLP workshop at LREC 2026, [10.63317/3ivad4jwtca2](https://doi.org/10.63317/3ivad4jwtca2) | Networks |
| Abreu et al., Predicting COVID-19 Vaccination Decision-Making Profiles Among Dutch Adults | *Studies in Health Technology and Informatics* 2026, [10.3233/shti260628](https://doi.org/10.3233/shti260628) | ML |
| Ali, Garcia-Bernardo, A Nationwide Study of the Effects of Parental Income and Education on Infant Health at Birth in The Netherlands | *International Journal for Population Data Science* 2026, [10.23889/ijpds.v11i5.3809](https://doi.org/10.23889/ijpds.v11i5.3809) | Networks or SoDa |
| Stausholm, Garcia-Bernardo, A Practical Guide to LinkedIn Advertising Reach Data for Social Science | 2026, [10.17617/2.3706150](https://doi.org/10.17617/2.3706150). **[you]** venue is unclear in OpenAlex | Taxation |
| Walentek, Garcia-Bernardo, Computational Methods in International Political Economy | SocArXiv 2025, [10.31235/osf.io/863bu_v1](https://doi.org/10.31235/osf.io/863bu_v1) | ML |
| Garcia-Bernardo, Gerbrands, Koemans, WebSweep | Software 2026, [10.5281/zenodo.18980898](https://doi.org/10.5281/zenodo.18980898) | SoDa |

Older work not on the site. Add to the full list only:

- Garcia-Bernardo, Haberly, Janský, Palanský, Secchini, The indirect costs of corporate tax avoidance exacerbate cross-country inequality. WIDER 2022, [10.35188/unu-wider/2022/164-8](https://doi.org/10.35188/unu-wider/2022/164-8)
- Reurink, Garcia-Bernardo, Firm Claims. In *Capital Claims*, Routledge 2022, [10.4324/9781003218487-14](https://doi.org/10.4324/9781003218487-14)
- Millán-Narotzky, Garcia-Bernardo, Diakité, Meinzer, Tax Treaty Aggressiveness. ICTD 2021, [10.19088/ictd.2021.015](https://doi.org/10.19088/ictd.2021.015)
- Garcia-Bernardo, Dodds, Johnson, Quantitative patterns in drone wars. *Physica A* 2015, [10.1016/j.physa.2015.09.055](https://doi.org/10.1016/j.physa.2015.09.055)

### Errors in existing entries

- **States versus Corporations** (2017) is listed under your publications, but the authors are Babić, Fichtner, and Heemskerk. **[you]** Remove it, or label it as related work? The link is also wrong: OpenAlex gives 10.1080/03932729.2017.1389151, and the site has …1389156.
- **Institutional shareholding** (2023) omits Guido Franco, gives the venue as "OECD Observer", and has no link. It is an OECD Economics Department Working Paper, [10.1787/d398e5b4-en](https://doi.org/10.1787/d398e5b4-en).
- **The promise and perils of using big data** (2018) lists four authors; there are nine, and Kevin Young is second.
- **Where is the global corporate elite?** (2016) is listed as an arXiv preprint. It appeared in *Sociologica*.
- **Uncovering the size of the illegal corporate service provider industry** (2022) links to arXiv. The published version is [10.1140/epjds/s13688-022-00334-w](https://doi.org/10.1140/epjds/s13688-022-00334-w).
- Name spelling varies: Jansky/Janský, Torslov/Tørsløv, Luken/Lüken, Ozgur/Özgür.
- ArtScraper is in the data file but shown on no page.

### Data file

- Store the DOI for every paper and link through it.
- Add a `date` to each record so that recent papers sort themselves.
- Remove `tags`. No page shows them, and labels such as "High impact" are readable in the public repo.

## 3. Teaching

- Use the same plain list as Research: title, years, one sentence, then level and institution.
- Drop "Click on the tiles below".
- Add a short "Interactive apps" paragraph that links to Apps.
- Show the other courses as one line each, with the years on the right.

| Course | Update |
|---|---|
| Network Science Summer School | Add 2025 (7–11 July) and 2026 (13–17 July). Say that you are course director. **[you]** Is `net-science.github.io` current? Search still shows the 2024 edition. |
| Digital Trace Data | Add 2025 (manual dated 19 August 2025). **[you]** 2026? |
| Processing Complex Data | Link to <https://processingcomplexdata.github.io/>. Rewrite the description: the course is now hackathon-style, and each group teaches one data type to the class. **[you]** "Upcoming", or already taught? |
| Data Visualization Workshop | The November 2025 edition is confirmed. **[you]** 2026? |
| Applied Data Science and Visualization | The UU catalogue calls it "Applied Data Analysis and Visualisation". The link goes to the 2022 course site. **[you]** Is there a newer link, and did you teach it in 2026? |

## 4. Apps

- Keep the image grid. Screenshots are useful here, unlike on Research and Teaching.
- Order the network apps as you would teach them: Intro to Networks, Network Algebra, Community Detection, Node Embeddings, Schelling. They are now in the order they were added.
- Remove the "Repo: marimo_…" line. It looks like a link but is not one.
- Shrink the screenshots. Five are 470–650 KB each, and one is 3840 px wide.

## 5. CV

- Add "Lead, ODISSEI Social Data Science (SoDa) team". **[you]** Start date? The current text says only "Development of software … in the SoDa team".
- PhD title: the CV says "Computational Political Science", and About says "Political Economy". **[you]** Which one is on the diploma?
- Add short Teaching and Selected Publications sections that link to those pages.
- **[you]** Add grants, awards, and invited talks from 2026. I found none by search.
- Offer a PDF. The only full version is an Overleaf link, and search engines still list an old `assets/CV.pdf` that is no longer in the repo.
- Remove the boxes around each section, to match the other pages.

## 6. Team

- Fix the phone layout: cards stay in two 188 px columns because a later CSS rule overrides the one-column rule.
- Remove your own card. It repeats About and lists every project.
- Cut "Projects Involved" from the cards, or shorten it to one line.
- **[you]** Confirm status and dates for everyone listed as current.
- **[you]** Andrea Longobucco appears only under Former, and a second entry is commented out in `_data/people.yml`. Which one should show?
- **[you]** Should the page also show the SoDa team, or link to the SoDa site? Recommendation: link, so there is one list to maintain.
- Add 2026 thesis supervision. **[you]** Names or themes?

## 7. Design, all pages

Keep the site as it is: one stylesheet, no framework, no new dependencies. The changes mostly remove things.

1. **Fix phone margins.** Text now touches the edge of the screen, because `.page-content` and `.header-row` reset the side padding set by `.container`.
2. **One accent colour.** Remove the ten band colours, the shadows, and the hover hints. Use thin lines between items.
3. **Narrower text.** Lines are about 1,000 px wide. Use an 880 px page with text up to about 700 px.
4. **Theme button on the menu row** on phones. It now wraps onto its own line.
5. **Follow the visitor's light or dark setting.** The site always starts in light mode.
6. **Host the fonts locally.** Same typefaces, but no request to Google on each visit. Include the extended Latin files, needed for names such as Babić.
7. **One SoDa link.** The header points to `www.odissei-soda.com`; everything else uses `odissei-soda.nl`.
8. **Stop publishing working files.** `Gemfile` and `scripts/` are currently served on the site.

Menu stays at six items: About, Research, Teaching, Apps, CV, Team.

## Order of work

1. Layout fixes and shared list style (section 7)
2. About
3. Publication data, then Research, project pages, and the full list
4. Teaching, with links to Apps
5. CV and Team, after the open questions are answered
6. Update `README.md`, run `scripts/validate_publications.py`, build, and check every page on desktop and phone, in light and dark

Steps 1 to 4 can start now. Where an answer is missing, the current text stays.
