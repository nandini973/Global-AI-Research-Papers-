# Global AI Research Papers: A Data Analytics and Visualization Study

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-0078D4)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL-217346)
![Python](https://img.shields.io/badge/Python-Data%20Profiling-3776AB?logo=python&logoColor=white)
![Data](https://img.shields.io/badge/Data-OpenAlex%20via%20Kaggle-orange)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

An end-to-end Power BI project that turns **5,396 highly cited AI research papers (2000-2026)** into a four-page interactive dashboard on a **star-schema data model with bridge tables**. It answers: *How has influential AI research changed across eras, who produces it, and does open access pay off?*

> Course project for **Data Analytics and Visualization (DAV)**, B.Tech CSE, **RV University, Bengaluru**. Report dated November 2026.

---

## Table of contents
1. [Dashboard preview](#dashboard-preview)
2. [Key findings](#key-findings)
3. [Dataset](#dataset)
4. [Project workflow](#project-workflow)
5. [Data model](#data-model)
6. [DAX measures](#dax-measures)
7. [Dashboard pages](#dashboard-pages)
8. [Tech stack](#tech-stack)
9. [How to run](#how-to-run)
10. [Repository structure](#repository-structure)
11. [Limitations](#limitations)
12. [Future work](#future-work)
13. [Team](#team)
14. [References](#references)

---

## Dashboard preview

| Overview | Trends and Topics |
|---|---|
| ![Overview](assets/dashboard-1-overview.png) | ![Trends and Topics](assets/dashboard-2-trends-topics.png) |
| **Geography and Institutions** | **Impact** |
| ![Geography and Institutions](assets/dashboard-3-geography-institutions.png) | ![Impact](assets/dashboard-4-impact.png) |

---

## Key findings

| Metric | Value |
|---|---|
| Papers analysed | **5,396** |
| Total citations | **20,510,891** (mean 3,801, median 2,396) |
| Open-access share | **49.15%** (2,652 papers) |
| International collaboration | **36.71%** of papers |
| Citation concentration | Top 10% of papers hold **41.8%** of citations (Gini = **0.50**) |
| Papers above the mean citations | **24.39%** |
| Coverage | 115 countries, 3,936 institutions, about 20,900 authors, 1,336 venues |
| Most cited paper | *Deep Residual Learning for Image Recognition* (226,825 citations, 2016) |

- **Impact is age-adjusted.** Citations per year peak at about **595 for 2017 papers**, so the Deep Learning era still leads.
- **Open access has grown fast**: 26% of top papers in 2000 to **82% in 2026**.
- **Open access vs closed (average citations):** OA is higher in 3 of 4 eras (Pre-DL 4,976 vs 4,195; DL Rise 5,413 vs 4,870; GenAI 909 vs 824), and slightly lower in the Transformer era (2,919 vs 2,978). Overall gap is **-4.96%**. This is descriptive, not causal.
- **Geography:** the United States appears on 2,701 papers, then the UK (757), China (577) and Germany (455). Top institutions: Stanford (216), Harvard (159), UC Berkeley (157), Google (155).
- **Fields:** about two-thirds of papers sit in Physical Sciences (64%). Computer Science's share moves from 35.3% to 45.6% across eras; Medicine rises from 2.5% to 11.0%, the fastest riser.

---

## Dataset

- **Source:** *Global AI Research Papers 2000-2026* by DarkMatterNet on Kaggle, built from [OpenAlex](https://openalex.org/). Retrieved August 2026.
- **Link:** https://www.kaggle.com/datasets/darkmatternet/global-ai-research-papers-2000-2026
- **Size:** 5,396 records, 53 source columns, file `openalex_ai_papers.parquet`.
- **Important:** this is a sample of about **200 highly cited AI-tagged papers per year**, not all AI research. 2026 is a partial year.

The data file is not committed here. Download it from Kaggle and place it in `data/` (see [How to run](#how-to-run)).

---

## Project workflow

```mermaid
flowchart LR
    A[Parquet source<br/>OpenAlex via Kaggle] --> B[Python profiling]
    B --> C[Power Query staging]
    C --> D[Clean missing values<br/>and standardise]
    D --> E[Split pipe-separated lists<br/>into bridge tables]
    E --> F[Map country codes<br/>to names and continents]
    F --> G[Unpivot citations<br/>2022 to 2026]
    G --> H[Derived fields]
    H --> I[Star schema model<br/>10 tables]
    I --> J[DAX measures]
    J --> K[4-page dashboard]
```

**Derived fields**
- `years_exposed` = 2027 minus publication year (used for age-adjusted citations)
- `ai_relevance`: High (score >= 0.5), Medium (>= 0.2), otherwise Low
- `collaboration_type`: International, Domestic, Single, Unknown
- `publication_type`, `team_size`
- `Possible Duplicate`: calculated column flagging repeated titles (about 239 rows)

**Eras** (used across the dashboard): Pre-Deep Learning (up to 2011), Deep Learning Rise (2012-2017), Transformer Era (2018-2022), Generative AI Era (2023+).

---

## Data model

A star schema with two fact tables, six dimensions and three bridge tables for the many-to-many links (papers to authors, institutions and countries).

```mermaid
erDiagram
    Dim_Date ||--o{ Fact_Papers : "publication date"
    Dim_Topic ||--o{ Fact_Papers : "primary_topic_id"
    Dim_Source ||--o{ Fact_Papers : "source_id"
    Fact_Papers ||--o{ Fact_Citations_Yearly : "work_id"
    Fact_Papers ||--o{ Bridge_Paper_Author : "work_id (both directions)"
    Fact_Papers ||--o{ Bridge_Paper_Institution : "work_id (both directions)"
    Fact_Papers ||--o{ Bridge_Paper_Country : "work_id (both directions)"
    Dim_Author ||--o{ Bridge_Paper_Author : "author"
    Dim_Institution ||--o{ Bridge_Paper_Institution : "institution"
    Dim_Country ||--o{ Bridge_Paper_Country : "country"
```

| Table | Type | Rows |
|---|---|---|
| Fact_Papers | Fact (31 columns) | 5,396 |
| Fact_Citations_Yearly | Fact (unpivoted 2022-2026) | 26,980 |
| Dim_Date | Dimension (calculated, 2000-2026) | 9,862 |
| Dim_Topic | Dimension | 871 |
| Dim_Source | Dimension (venues) | 1,337 |
| Dim_Author | Dimension | 20,898 |
| Dim_Institution | Dimension | 3,936 |
| Dim_Country | Dimension | 115 |
| Bridge_Paper_Author | Bridge | 27,415 |
| Bridge_Paper_Institution | Bridge | 14,777 |
| Bridge_Paper_Country | Bridge | 8,034 |

Plus the parameter tables **Top N**, **Pareto Percentile**, **Explore By**, and a `_Measures` table.

**Relationships**
- Fact_Papers to Dim_Topic, Dim_Source and Dim_Date: many-to-one, single direction.
- Fact_Citations_Yearly to Fact_Papers: many-to-one, single direction.
- Bridge tables to Fact_Papers (on `work_id`): many-to-one, **both directions**.
- Bridge tables to their dimension (author, institution, country): many-to-one, single direction.

---

## DAX measures

Measures live in the `_Measures` table and are grouped in display folders.

| Folder | Measures |
|---|---|
| Core | Total Papers, Total Citations, Avg Citations per Paper, Median Citations, Citations per Year, Recent Citations (2024-26) |
| Open Access | OA Papers, OA %, Avg Citations OA, Avg Citations Closed, OA Citation Advantage %, OA % Prev Year, OA % Change (pp) |
| Collaboration | Avg Authors per Paper, International Collab %, Citations per Author |
| Trends | Yearly Citations, Citations YoY %, Share of Papers %, Citations per Year (3Y Rolling) |
| Rankings | Country Rank, Institution Rank (RANKX) |
| Top N | Top N Value, Papers (Top N Countries), Papers (Top N Institutions) |
| Insights | Most Cited Paper, Top 10% Citation Share, Top X% Citation Share, Gini Coefficient |
| Distribution | Citations Std Dev, CoV, Skewness, P90/P10 Ratio, % Papers Above Average |
| Geography | Countries Represented, Institutions Represented |
| Titles | Dashboard Title (dynamic page headings) |

Example, age-adjusted impact:
```DAX
Citations per Year =
AVERAGEX ( Fact_Papers, DIVIDE ( Fact_Papers[Citations], Fact_Papers[years_exposed] ) )
```

**Interactive parameters**
- **Top N**: `GENERATESERIES(5, 20, 1)`, default 10
- **Pareto Percentile**: `GENERATESERIES(0.05, 0.5, 0.05)`, default 0.10
- **Explore By**: field parameter (Country, Institution, Field, Venue)

---

## Dashboard pages

| # | Page | Question answered | Highlights |
|---|---|---|---|
| 1 | **Overview** | What are we looking at, and what are the headline numbers? | KPI cards, citations per year by era, open-access donut, most cited paper, top 10% citation share |
| 2 | **Trends and Topics** | How has influential AI research changed across the four eras? | Age-adjusted impact line (with 3-year rolling), field treemap, field share by era table |
| 3 | **Geography and Institutions** | Which countries and institutions produce influential AI research? | Top 10 countries, world map, top institutions table, Explore By selector |
| 4 | **Impact** | Does open access pay off, and how unequal are citations? | OA gap, Gini, top X% share, OA growth trend, OA vs closed by era, top 20 cited papers |

Slicers on every page: Year, Era, AI Relevance, Publication Type, plus a Reset button.

---

## Tech stack

- **Power BI Desktop**: modelling, visuals, bookmarks and navigation
- **Power Query (M)**: staging and transformation
- **DAX**: measures, calculated table and column
- **Python**: initial data profiling
- **Parquet**: source format

---

## How to run

1. Install **Power BI Desktop** (Windows).
2. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repo>.git
   ```
3. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/darkmatternet/global-ai-research-papers-2000-2026) and put `openalex_ai_papers.parquet` in the `data/` folder.
4. Open the `.pbix` file in `powerbi/`.
5. If Power BI cannot find the data: **Home > Transform data > Data source settings**, then point the source to your local `data/openalex_ai_papers.parquet` and click **Refresh**.

---

## Repository structure

```
.
├── README.md
├── assets/                       # dashboard screenshots used above
│   ├── dashboard-1-overview.png
│   ├── dashboard-2-trends-topics.png
│   ├── dashboard-3-geography-institutions.png
│   └── dashboard-4-impact.png
├── data/                         # place the Kaggle parquet here (not committed)
├── docs/                         # project report PDF and presentation
└── powerbi/                      # the .pbix file
```

---

## Limitations

- Sample of highly cited papers only; results do not describe all AI research.
- AI tagging in OpenAlex is noisy, so some papers may be only loosely AI related.
- 2026 is a partial year.
- Citation-age bias: older papers have had longer to collect citations (partly handled by citations per year).
- Missing bibliographic data for some records; identifier alignment across sources is imperfect.
- No funding data.
- Open access vs citations is descriptive and does not show causation.

## Future work

- Expand the dataset beyond the sample.
- Better AI classification of papers.
- Field-normalised citation indicators.
- Collaboration network analysis.
- Funding analysis.
- Automated data refresh.
- Machine learning to detect emerging topics.

---

## Team

| Name | USN |
|---|---|
| Ananya N L | 1RUA24CSE0046 |
| Isha Jain | 1RUA24CSE0172 |
| Likhitha K M | 1RUA24CSE0223 |
| Nandini Reddy | 1RUA24CSE0274 |

**Guide:** Vinod Kumar Raju, Assistant Professor
**Institution:** RV University, Bengaluru, B.Tech Computer Science and Engineering

---

## References

- DarkMatterNet. *Global AI Research Papers 2000-2026*. Kaggle. https://www.kaggle.com/datasets/darkmatternet/global-ai-research-papers-2000-2026
- OpenAlex. https://openalex.org/
- Microsoft Learn: Power Query, DAX and Power BI star schema guidance.

## License

Academic project. Add a license of your choice (for example MIT) before making the repository public.
