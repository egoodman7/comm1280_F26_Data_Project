# Fraternity Hazing and Campus Transparency: Conversation Behind Numbers 

**Group 6:** Sarah Gebremeskel and Elle Goodman

## Project Overview

This project explores how, in the U.S., public understanding of university, on-campus, hazing is largely shaped by institutional reporting practices. Across selected states, we have examined 1) discrepancies in hazing transparency and 2) alcohol involvement in fatal fraternity hazing cases, both using publicly available data.

## Research Questions

1. How does public hazing reporting coverage vary across states?
2. How frequently is alcohol involved in documented fatal fraternity hazing cases?

## Data Sources

- [HazingInfo — The State of Hazing in America](https://hub.hazinginfo.org/blog/state_of_hazing_america)
- [HazingInfo — Hazing Deaths Database](https://www.hazinginfo.org/database-filter)
- [Hank Nuwer — Hazing Deaths Archive](https://www.hanknuwer.com/hazing-destroying-young-lives/)

## Project Navigation

### Datasets

- [State-level hazing dataset](data/state_hazing.csv)
- [Fraternity hazing dataset](data/fraternity_hazing.csv)

### Data Analysis

- [Campus transparency analysis](data_analysis/state_transparency.ipynb)
- [Alcohol Involvement and Geographic Analysis](data_analysis/alcohol_and_place.ipynb)

### Data Story

- [Final findings and visualizations](data_story/README.md)

### Presentations

- [Project presentations](presentations/)

## Key Findings

Our state-level analysis identifies substantial variation in public hazing reporting coverage across four selected states with disclosure requirements.

From our 2016-2026 analysis of the documented fatal hazing records, we found  alcohol to be a frequently documented factor, indicated by approximately 62.5% of the entries collected.  

## Limitations

The true prevalence of hazing across U.S. campuses is not fully reflected in publicly documented hazing incidents. Discrepancies in availability, reporting methods/practices, and patterns can improperly influence observed patterns. Our fraternity-specific analyses focus on the documented fatal cases, while our state-level data set includes various organization types. 

We cannot formally establish whether alcohol involvement leads to an increase in the probability of fatality since there is no set of "non-fatal" cases to compare with. 

## Future Research

Due to the final limitation mentioned above, inclusion of non-fatal incidents could positively supplement future research. This also goes for including institutional characteristics and campus culture variables (however that can be measured).

## Tools

Python, Pandas, Matplotlib, Jupyter Notebook, and GitHub.
