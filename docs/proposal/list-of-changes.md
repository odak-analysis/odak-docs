# List of Changes — Revised Project Proposal

**Project:** ODAK: Observe, Detect, Analyze, Know (formerly HASAT: Harvest Advisory System for Agricultural Timing)

**Advisor:** Prof. Dr. Mehmet Süleyman Ünlütürk

## Topic change

The advisor's review of HASAT stated that its harvest recommendations would have to be justified scientifically with a food engineer. The team therefore dropped HASAT on 16.10.2026 and, with the advisor's agreement, chose a new topic: ODAK, privacy-preserving store analytics from a store's existing security cameras. The Course Coordinator was contacted about the change. All sections were written anew for ODAK, and every reviewer comment on HASAT was applied to the new proposal wherever it also holds for ODAK.

## Changes made to address the reviewers' comments

| Reviewer | Comment | Change in the revised proposal | Section |
|---|---|---|---|
| MSU | Is the required data available? | Each dataset is listed with its purpose: MERL Shopping [18] for reach detection, RetailAction [7] for real-store tests, MOT20 [19] for tracking; all are free for research use. Our own mock-store recordings, made with written consent, cover staff–customer separation and serving, for which no open dataset exists. The risk of missing data and its mitigation are in Table I. | Resource Requirements; Table I |
| MSU | Recommendations must be justified scientifically with a food engineer; maturity index alone may not be enough. | Specific to HASAT; it led to the topic change. ODAK's metrics build on published research cited in the Introduction: understaffing and lost sales [2], shelf behavior and purchase conversion [20], conversational groups and interpersonal distances [14], [15]. The accuracy of each metric is measured against human labels (Objectives 1–3). | Introduction; Aim and Objectives |
| UA | Methodology section is missing; the development methodology and the machine learning workflow are not described. | New Methodology section: development methodology (Scrum, Jira, a GitHub branch and reviewed pull request per issue, tests in every sprint), system architecture (Fig. 3) and a six-step machine learning workflow (data, annotation, models, own logic, evaluation, edge optimization). | Methodology |
| UA | Resource requirements (hardware, software, external APIs, datasets, computing) are not specified. | New Resource Requirements section with hardware, computing, software, data, external APIs (none) and cost (none). | Resource Requirements |
| DÖ | Methodology is missing. | Addressed together with UA's comment (see above). | Methodology |
| DÖ | System requirements are missing. | New High-level Requirements section with six functional requirements and the system requirements for stores and users. | High-level Requirements |
| DÖ | Non-functional requirements are missing. | Seven non-functional requirements (performance, accuracy, privacy, usability, portability, security, reliability), linked to the measurable objectives where possible. | High-level Requirements |
| DÖ | The proposal gives the impression that the team has little idea how to implement the project. | Architecture figure (Fig. 3), machine learning workflow, minimum and target levels for every objective, and a risk table with mitigations. | Methodology; Aim and Objectives; Table I |
