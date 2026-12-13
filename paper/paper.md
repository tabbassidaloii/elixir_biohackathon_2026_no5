---
title: 'BioHackEU26 report: A submission and visualisation interface for sharing community interoperability practices'
title_short: 'BioHackEU26 #5: community interoperability practices'
tags:
  - interoperability
  - research data management
  - community practices
  - FAIR
authors:
  - name: Bilgehan Nevruz
    orcid: 0009-0008-5127-6679
    affiliation: 1
    role: Software, Visualization, Writing – review & editing
  - name: Nick Juty
    orcid: 0000-0002-2036-8350
    affiliation: 2
    role: Conceptualization, Project administration, Writing – review & editing
  - name: Flavio Licciulli
    orcid: 0000-0002-1861-8947
    affiliation: 3
    role: DSW Knowledge Model implementation, Writing – review & editing
  - name: Toni Hermoso Pulido
    orcid: 0000-0003-2016-6465
    affiliation: 4
    role: Software, Writing – review & editing
  - name: Tooba Abbassi-Daloii
    orcid: 0000-0002-4904-3269
    affiliation: 1
    role: Conceptualization, Project administration, Writing – original draft
affiliations:
  - name: Amsterdam UMC, Amsterdam, The Netherlands
    ror: 05grdyy37
    index: 1
  - name: The University of Manchester, Manchester, United Kingdom
    index: 2
  - name: Institute of Biomedical Technologies (ITB), National Research Council (CNR), Italy
    ror: 04ehykb85
    index: 3
  - name: Centre for Genomic Regulation (CRG), The Barcelona Institute of Science and Technology, Barcelona, Spain
    ror: 03wyzt892
    index: 4
date: November 2026
cito-bibliography: paper.bib
event: BH26EU
biohackathon_name: "BioHackathon Europe 2026"
biohackathon_url: "https://biohackathon-europe.org/"
biohackathon_location: "Barcelona, Spain, 2026"
group: Project 5
git_url: https://github.com/tabbassidaloii/elixir_biohackathon_2026_no5
authors_short: Nevruz, B. \emph{et al.}
---

# Abstract

Interoperability practices developed within research projects, institutes, and scientific communities are often scattered across presentation slides, internal wikis, spreadsheets, and email threads. Because they are rarely documented in a consistent format, these practices are hard to find, compare, and reuse. In Project 5 at BioHackathon Europe 2026, we developed a self-service submission and visualisation workflow built around the RDMkit Data Life Cycle.

Historically we have tried to capture these community practices through surveys, spreadsheets and guided interviews. These methodologies do not scale, are not easily systematically applied, are time-consuming, and questions and answers often require post-collection harmonisation and integration. For those reasons, we have implemented a portal to simplify this process, and to visualise those best practices. We firstly reviewed our existing 41-question lifecycle survey questions and mapped its expected answers (fields) to relevant controlled vocabularies, ontologies, registries, and community standards. For example, questions around databases used for source data or upload destinations for data can be prepopulated from a registry of 'databases' such as FAIRsharing. Based on such information, we designed an interface which provides dropdown selections from these 'dropdown sources'. Furthermore, where a contribution from a submitter cannot be provided from a suitable dropdown option, we incorporate free-text inputs. A large language model (LLM) proposes matching resources, registry lookups verify them, and curators check that each term fits its question before the mapping is fed back to the drop down options for future contributors. Submitted practices can be exported in machine-readable formats (JSON and YAML) and explored across different visual views, while keeping the respondents' original descriptions intact, capturing information necessary for attribution and credit. Hosted on GitHub Pages alongside public documentation, the platform gives communities an open, maintainable way to share, compare, and refine their interoperability practices.

# Introduction

Research communities regularly encounter the same practical challenges: capturing data and metadata, choosing identifiers and file formats, selecting tools, depositing outputs, and maintaining reproducibility. Because these practices are typically documented informally for local audiences or within particular specialised communities of researchers, interested external parties such as data stewards or researchers working cross domain or those new to a field struggle to see how those domains undertake particular tasks, which resources, tools, standards or formats they typically use.

An ongoing ELIXIR Interoperability Platform effort has been collecting these practices through guided interviews structured around the RDMkit Data Life Cycle [@Alper2025]. Having a facilitator helps respondents interpret the questions, but relying on one-on-one interviews and manual synthesis does not scale well. In Project 5, we set out to turn this interview process into a lightweight, self-service workflow that records practices in their community context and connects them to relevant resources such as FAIRsharing [@Sansone2019], bio.tools [@Ison2016], software repositories, repository registries, standards, and ontologies.

Our work focused on five main objectives:

1. Convert the guided questionnaire into a self-service submission workflow, simplifying contribution and downstream integration.
2. Represent submitted practices in structured, machine-readable formats (JSON and YAML), enabling standardised import/export into other systems and processes.
3. Link applicable fields to ontologies, registries, standards, databases, and role vocabularies, enabling interlinking into RDM ecosystem resources supporting FAIR data management [@Wilkinson2016].
4. Define visual views ranging from high-level community overviews to detailed breakdowns of tasks, tools, inputs, outputs, and contributors, enabling insightful query to facilitate future research and to recognise important components of the ecosystem.
5. Set up a review process so validated free-text answers can be added to the dropdown options for future submissions, enabling the creation of a comprehensive and extensible cross-community resource.

Target users include researchers looking for examples from similar domains, data stewards documenting local practices, community coordinators, and maintainers of RDM resources.

# Approach

## Design inputs and workstreams

Starting from the existing lifecycle questionnaire, synthesis spreadsheets, and mock examples, we divided the work into four tracks: (1) user interface and visualisation requirements, (2) mapping questions to controlled terms and registries, (3) a review process for adding vetted free-text answers to future dropdown menus, and (4) links to existing RDM resources.

## Questionnaire and terminology mapping

We went through each survey question to identify which concept it captures, to what type of resource applies, and which controlled terms or registries could be used to pre-populate a dropdown menu for automated suggestions to the user/contributor. These mappings are meant to supplement, not overwrite, the respondent's original wording, which is stored. Free text contributions are subject to human review, and are stored for posterity. 

## Submission and curation workflow

Users can enter data in four ways: by filling out the questionnaire in the Data Stewardship Wizard (DSW) [@Pergl2019] and importing the output, by completing the form directly in the web interface, by loading an existing (for example where someone started a submission but did not finish) JSON practice file, or by using the "Fill it with Agent" prompt to draft a structured JSON practice file from existing project documentation. A common central JSON file supplies the reviewed dropdown options to both DSW and the web interface, ensuring consistency between submission interfaces.

When none of the listed options fit, respondents can enter free text. A review service turns each free-text answer into candidate registry and ontology terms: an LLM proposes them, and registry lookups check them. The respondent confirms the proposed terms. An administrator then checks that each term fits its question (for instance, that a file format has not been entered where an analysis operation is expected) before approved terms are added to the shared options file.

```mermaid
graph TD;
    subgraph Master Vocabulary Repository
        OPT[Master Options JSON File<br/>Central Controlled Vocabulary Store]
    end

    subgraph Data Entry & Ingestion
        OPT -->|Populates Dropdown Options| A1[Fill Questionnaire in DSW]
        OPT -->|Populates Dropdown Options| A2[Fill Questions Directly on UI]
        A1 -->|Export DSW File| B1[Upload DSW Output to UI]
        A2 --> C[Submission & Visualisation UI]
        A3[Existing Practice JSON] -->|Load JSON| C
        A4[Fill it with Agent Prompt] -->|Paste Draft JSON| C
        B1 --> C
    end

    subgraph Controlled Vocabulary & LLM Mapping
        C -->|Select Pre-mapped Choice| D1[Dropdown Options: T4FS / EDAM / bio.tools]
        C -->|Enter Free-Text Answer| D2[LLM Proposal & Registry Check]
        D2 -->|Review & Confirm Mapping| C
    end

    subgraph User Visualisation & Comparative Analysis
        C -->|Submit Practice Object| E1[Network Graph Visualisation]
        E1 -->|Cross-Comparison| E2[Compare with Historical Community Responses]
        E1 -->|Export Diagrams| E3[Download SVG / PNG / JSON]
    end

    subgraph Admin Validation & Feedback Loop
        C -->|Submit for Curation| F1[Admin Review & Fit Check]
        F1 -->|Class & EDAM Region Check| F2[Validate Free-Text & Ontology Mappings]
        F2 -->|Add Approved New Options| OPT
    end
```

## Visualisation requirements

We defined four levels of detail for exploring the submitted practices:

1. **Community view:** An overview of a single community's practices across the RDM lifecycle.
2. **Multi-community view:** A side-by-side comparison across different domains or projects.
3. **Phase view:** A focused look at one or more selected RDM data lifecycle stages.
4. **Task view:** A detail card showing the tools, inputs, outputs, and roles for a specific task, along with both the mapped terms and the respondent's original text.

We also outlined supporting interface features, including a lifecycle wheel, search by topic or data type, visual markers for incomplete sections, and filtering by data type, role, community, or ELIXIR Node expertise.

# Results

## Questionnaire-to-resource mapping

We carried out an initial review of all 41 survey questions across the seven lifecycle stages, grouped them into seven resource categories (`database`, `tool`, `ontology`, `registry`, `individual document`, `community standard`, and `roles`), and linked each item to controlled vocabularies or registries such as EDAM [@Ison2013] and Terms4FAIRskills (`T4FS`) [@LeFranc2021] (Table 1).

Table: Summary of questionnaire sections mapped to resource types and candidate vocabularies or registries.

| Lifecycle section | Target concepts | Resource types | Candidate ontologies and registries |
| :--- | :--- | :--- | :--- |
| **1. Plan** | Authoring tools, storage, validation, guidance, roles | tool, database, registry, individual document, community standard, roles | DSW, FAIRsharing, RDMkit, `T4FS` |
| **2. Collect** | Object types, formats, SOPs, persistent identifiers, QA roles | ontology, tool, community standard, registry, roles | EDAM (`format`), FAIRsharing, DataCite, `T4FS` |
| **3. Process** | Cleaning steps, standardisation, integrity checks, QC roles | tool, community standard, roles | EDAM (`operation`), WorkflowHub, `T4FS` |
| **4. Analyse** | Analytical methods, software, reproducibility, visualisation, training | ontology, tool, registry, community standard, roles | EDAM, SWO, bio.tools, ELIXIR TeSS, FAIR Cookbook |
| **5. Preserve** | Repositories, backups, archiving policies, certification | database, tool, individual document, community standard, roles | re3data, FAIRsharing, CoreTrustSeal, `T4FS` |
| **6. Share** | Shared objects, platforms, legal/ethical constraints, metadata | database, individual document, community standard, roles | Zenodo, ENA, DUO, Dublin Core, `T4FS` |
| **7. Reuse** | Reuse planning, standards, licences, discoverability | community standard, individual document, registry, roles | SPDX, DataCite, Schema.org, `T4FS` |

## Prototype implementation and GitHub-hosted deployment

We built an initial web prototype (`https://bh.bilgehan.nl/submit`) and matching DSW templates backed by the shared JSON options file, together with a review service that maps free-text answers to registry and ontology terms (next section). In the interface, users can complete submissions via direct form entry, DSW import, existing JSON upload, or the `"Fill it with Agent"` prompt, and explore submitted practices in an interactive network view.

![Self-service submission interface showing the seven-stage RDMkit lifecycle stepper, curated dropdown options, and the "Fill it with Agent" workflow.](figures/submit-interface.png)

The network visualisation frames mapped terms around the seven-stage RDMkit Data Life Cycle ring and provides switchable **Community** and **Role** views, enabling users either to compare practices across scientific domains or to inspect tools, standards, and stage responsibilities by stakeholder role (such as Data Steward or Researcher). Users can also export machine-readable records (JSON and JSON-LD) and download per-submission lifecycle diagrams in SVG, PNG, PDF, and draw.io formats. To make it easier for the community to contribute new practices and help maintain the site through pull requests, the submission, exploration, and documentation portal is deployed on GitHub Pages (`https://biocorecrg.github.io/biohackathon-community-practices-2026/` and `https://biocorecrg.github.io/biohackathon-community-practices-2026/docs/`).

![Interactive RDM Data Life Cycle network view displaying practices across the seven lifecycle stages with switchable Community and Role perspectives.](figures/network-view.png)

## LLM-assisted term mapping and admin review

We built a review service that turns free-text answers into registry and ontology terms. It sends each answer to an LLM, together with its question and the resource classes that question accepts. The model lists the software, databases, standards, file formats, roles and EDAM topics the answer names, and gives a short reason for each. The prompt tells it to report only what the answer mentions and never to invent an identifier. We treat this output as a proposal, not a mapping. Software is looked up in bio.tools, EDAM terms in the Ontology Lookup Service (OLS4), and standards in FAIRsharing. If the registry name does not match the answer, the identifier is dropped. Confidence comes from this registry check, not from the model. Each proposal keeps the answer excerpt and the reason it came from, so respondents and administrators can see why a term was suggested. When no model is configured, a rule-based extractor proposes the candidates instead.

A verified term can still answer the wrong question. Each question therefore has an expectation profile: the resource classes it accepts and the EDAM branches its answers should or should not fall under. A fit check compares each item with this profile in two ways. A class check catches a tool given where a community standard is expected. A region check, which uses the EDAM hierarchy in OLS4, catches a file format given where an analysis operation is expected. Both checks are deterministic and use no LLM. Each item is marked `fit`, `check`, `mismatch` or `unassessable`. The admin page lists flagged items first with the reason and suggests a better question where one exists. The administrator can move, keep or replace the item, or re-run a registry lookup that failed. Moves carry over into the published, curated set.

We calibrated the fit check on the curated practices, using 158 correctly placed items and 474 misplaced cases created by moving each item to a random question in another lifecycle stage, three times. Counting only `mismatch` verdicts as flags, precision was 0.90 and recall 0.12; counting `check` as well, precision was 0.84 and recall 0.29. Low recall reflects sparse annotation: only 23 of 148 practices carry EDAM terms directly, while another 19 name a bio.tools-registered tool whose record could supply them. Some profiles were also narrower than real answers. Question 4.1, for example, excludes tools, yet its curated practices list them, so the question or its profile needs revising.

## Visualisation mockups and seed examples

Building on initial UI mockups for the lifecycle wheel, search bar, incomplete-section indicators, and task detail cards, the live interface integrates four curated seed communities (**Biomedicine**, **Metabolomics**, **Metagenomics**, and **Multiomics**) alongside community-contributed submissions to demonstrate cross-domain comparison and role-based exploration.

# Discussion

## Cross-project alignment

Discussions with other BioHackathon projects helped clarify our data model and integration plans:

- **Credit and recognition (Project #6):** Conversations with Project #6 highlighted three open design questions for attribution: accounting for differences in a person's role and resourcing across a project, institute, or infrastructure; allowing multiple people or roles to be attached so credit is not limited to a single team representative; _and crediting individual tasks and task components (such as specific tools used within a step) rather than only the whole submission._(I'm not sure about this bit - Nick)
- **Tool registries (Project #20):** Initial discussions with `bio.tools` developers focused on pushing tool-usage information from submitted practices to the registry, specifically which tool is used in a task and at which stage of the data lifecycle. While `bio.tools` already supports `EDAM:operation`, their team noted they may adjust their data model to better capture lifecycle context.
- **Semantic framework standards (Project #3):** We checked for overlap with Project #3 and identified their group as potential contributors of community practice records.

- Discussions around interface implementation were also undertaken with various individuals, including UX experts working in other project teams. Input was also received from the ELIXIR Atlas team.

## Remaining decisions and next steps

1. **Refining the questionnaire-to-resource mapping:** Review and validate the initial mapping across all 41 questions with domain experts and ontology maintainers to confirm that the selected vocabularies, registries, and dropdown options fit each field. We have also allowed feedback in the interface for each question, for example enabling submitters to highlight missing resources that could be used to populate the dropdown selections.
2. **Syncing with existing RDM resources:** Set up automated workflows to exchange practice records and updated vocabulary lists between GitHub, RDMkit Tool Assemblies, DSW knowledge models, and FAIRsharing. Initial discussions are underway with bio.tools, and are slightly more advanced with RDMkit and FAIRsharing.
3. **Curation rules and production setup:** Move the LLM term-suggestion step into production and agree on clear review criteria for pull requests and new dropdown options. Create an 'admin' team and agree a process to review 'free text' mappings. Extend the fit check with a verdict for the whole answer, similarity scores for nearby terms and mappings between ontologies; show its warnings in the submission form without blocking it; add an overview grid of questions × communities; and revise the question profiles that calibration found too narrow.
4. **Broader testing and naming:** Add example practices from more domains, test the interface with data stewards, and choose a permanent name for the tool.

## Acknowledgements

We thank the BioHackathon Europe 2026 organisers, ELIXIR Europe, and the ELIXIR Interoperability Platform for supporting Project 5.

# References

```{=latex}
\AtEndDocument{%
}
```
