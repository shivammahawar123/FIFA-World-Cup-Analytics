# FIFA World Cup Analytics

## Project Report

### Author

Shivam Mahawar

---

# 1. Introduction

The FIFA World Cup is the most prestigious international football tournament, bringing together nations from across the globe every four years. With the FIFA World Cup 2026 generating significant excitement among football fans, I decided to build a sports analytics project that combines historical tournament analysis with modern data visualization techniques.

The objective of this project was not only to explore FIFA World Cup history but also to demonstrate end-to-end data analytics skills, including data auditing, data preparation, exploratory analysis, KPI design, and dashboard development using Power BI.

The project analyzes FIFA World Cup tournaments from 1930 to 2022 and provides insights into tournament evolution, match outcomes, squad composition, and championship legacy.

---

# 2. Project Objectives

The primary objectives of this project were:

* Analyze historical FIFA World Cup performance from 1930–2022.
* Study tournament growth and participation trends.
* Examine goal-scoring and match outcome patterns.
* Analyze squad demographics and player experience in the 2022 FIFA World Cup.
* Evaluate championship success and football legacy across nations.
* Build an interactive Power BI dashboard for exploratory analysis.
* Showcase practical data analytics and visualization skills through a real-world sports dataset.

---

# 3. Dataset Overview

The project uses datasets provided through Maven Analytics, which are based on historical FIFA World Cup records and related football datasets.

### Datasets Used

#### World Cup Tournaments

Contains tournament-level information such as host country, winner, runner-up, third place, fourth place, number of teams, matches played, and goals scored.

#### World Cup Matches

Contains match-level information from FIFA World Cup tournaments, including teams, scores, stages, and outcomes.

#### International Matches

Historical international football match dataset used for additional context and enrichment.

#### Qatar 2022 World Cup Matches

Contains match-level data for the FIFA World Cup Qatar 2022 tournament.

#### Qatar 2022 World Cup Squads

Contains player-level information for all participating teams.

#### Qatar 2022 World Cup Groups

Contains group-stage information and qualified teams.

### Data Coverage

* Tournament Period: 1930–2022
* Total World Cups: 22
* Total Historical Matches: 900+
* Total Players Analyzed: 831
* Participating Teams in 2022: 32

---

# 4. Project Workflow

The project followed a structured analytics workflow from raw data assessment to dashboard development.

## Data Audit

The first stage involved auditing all datasets to evaluate data quality and completeness.

Audit activities included:

* Dataset inventory review
* Data type validation
* Missing value analysis
* Duplicate detection
* Primary key validation
* Tournament coverage verification

The audit confirmed that the datasets were suitable for analysis with only minor quality issues requiring attention.

## Data Enrichment

The historical World Cup dataset did not fully include final tournament outcomes for Qatar 2022.

To address this limitation, tournament records were enriched with official 2022 results:

* Winner: Argentina
* Runner-Up: France
* Third Place: Croatia
* Fourth Place: Morocco
* Goals Scored: 172

A new enriched dataset was created and used throughout the remainder of the project.

## Data Cleaning

Data cleaning focused on improving consistency and analytical usability.

Activities included:

* Missing value treatment
* Data type standardization
* Validation of unique identifiers
* Consistency checks across datasets
* Quality assurance testing

The cleaned datasets were then prepared for exploratory analysis and dashboard development.

## Exploratory Data Analysis

Exploratory analysis was conducted to identify historical trends and uncover meaningful patterns before dashboard design.

Areas explored included:

* Tournament growth
* Goal-scoring trends
* Match outcome distributions
* Team performance patterns
* Squad demographics
* Championship history

## KPI Framework Design

Key metrics were identified and designed to support dashboard storytelling and decision-making.

Examples include:

* Total World Cups
* Total Goals
* Total Matches
* Champion Nations
* Average Goals per Match
* Average Player Age
* Home Nation Titles
* Final Appearances

---

# 5. Dashboard Overview

The final Power BI solution consists of four analytical pages.

## Historical Analysis

Provides an overview of FIFA World Cup history from 1930–2022.

The page focuses on:

* Tournament growth
* Participation trends
* Historical champions
* Goals scored
* Host nation performance

## Match Analysis

Provides match-level insights into World Cup competition.

The page examines:

* Goals by stage
* Match outcomes
* Scoring trends
* Knockout performance
* Average goals per match

## Squad Analysis

Analyzes player demographics from the FIFA World Cup Qatar 2022 tournament.

The page includes:

* Age distribution
* Position distribution
* League representation
* International experience

## Champions & Legacy

Explores historical success and football legacy.

The page focuses on:

* Championship titles
* Runner-up appearances
* Final appearances
* Penalty shootout success
* Host nation victories

---

# 6. Key Findings

## Historical Findings

* Brazil is the most successful FIFA World Cup nation with five championships.
* Only eight nations have won the FIFA World Cup since 1930.
* Tournament participation expanded significantly, growing from 13 teams in early editions to 32 teams in modern tournaments.
* Match volume increased alongside tournament expansion.

## Match Findings

* Group-stage matches account for the largest share of goals scored.
* Home teams historically win more than half of all matches.
* Average goals per match have become more stable in modern tournaments.
* Knockout rounds generally feature more tactical and defensive football.

## Squad Findings

* The average player age during the 2022 World Cup was approximately 27 years.
* Most players were between 23 and 31 years old.
* European leagues dominate player representation.
* Midfielders and defenders make up the largest share of squad positions.

## Legacy Findings

* Germany has the highest number of World Cup final appearances.
* Host nations rarely convert home advantage into championships.
* Argentina and Germany have historically performed strongly in penalty shootouts.
* Consistent top-four finishes are a strong indicator of long-term football success.

---

# 7. Tools and Technologies

The following tools were used throughout the project:

### Data Processing

* Python
* Pandas
* NumPy
* Jupyter Notebook

### Data Visualization

* Power BI
* DAX
* Power Query

### Documentation and Version Control

* Markdown
* Git
* GitHub

---

# 8. Conclusion

This project demonstrates a complete analytics workflow using historical FIFA World Cup data. Beginning with data auditing and preparation, the project progressed through enrichment, cleaning, exploratory analysis, KPI design, and dashboard development.

The resulting Power BI dashboard provides insights into tournament history, match performance, squad composition, and championship legacy while showcasing practical data analytics skills.

Beyond football analytics, this project highlights the ability to transform raw datasets into meaningful visual stories using Python, Power BI, and structured analytical thinking.
