# Replication Package

This repository contains the replication package for the paper **"Beyond the Merge: A Systematic Literature Review of AI-Generated Pull Request Outcomes."**

The review synthesizes 25 primary empirical studies on the outcomes of AI-generated (agentic) pull requests, organized around five research questions:

- **RQ1** — What outcome definitions and metrics do studies use to measure whether an AI-generated PR succeeds?
- **RQ2** — Why are AI-generated pull requests rejected or left unmerged?
- **RQ3** — How much review effort do AI-generated pull requests cost maintainers, and what makes that cost go up?
- **RQ4** — Which AI-generated pull requests get merged quickly and easily, and why?
- **RQ5** — What questions about AI-generated pull requests do the existing studies fail to answer?

## Data extraction

The per-study extraction is stored as structured JSON rather than a spreadsheet, with one record per primary study (`P01`–`P25`). Initial level data extraction for the group of selected papers was done in the spreadsheet. Together these files document, for every included study, how its PR-level outcomes were operationalized, which research questions it informs, whether it reused the AIDev/AIDev-POP dataset, how it attributed PRs to agents, and the evidence it contributes to the RQ2–RQ5 analyses. They are the inputs to the synthesis tables and figures in the paper.


## Purpose

This replication package is provided to increase the transparency and reproducibility of the review. It lets readers inspect the study-selection and data-extraction process, understand how the final set of 25 studies was characterized, and verify the data underlying the answers to the five research questions.
