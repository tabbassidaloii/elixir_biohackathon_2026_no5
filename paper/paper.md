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

Historically we have tried to capture these community practices through surveys, spreadsheets and guided interviews. These methodologies do not scale, are not easily systematically applied, are time-consuming, and questions and answers often require post-collection harmonisation and integration. For those reasons, we have implemented a portal to simplify this process, and to visualise those best practices. We firstly reviewed our existing 41-question lifecycle survey questions and mapped its expected answers (fields) to relevant controlled vocabularies, ontologies, registries, and community standards. For example, questions concerning databases, repositories, standards and policies can draw on FAIRsharing, while complementary resources such as bio.tools and EDAM provide descriptions of software tools and services, and controlled terms for data types, formats and operations, respectively. Based on this mapping, we developed an interface that provides dropdown selections from a shared set of curated options, with further integration of external resources planned. Furthermore, where a contribution from a submitter cannot be provided from a suitable dropdown option, we incorporate free-text inputs which are subsequently curator-reviewed and an appropriate mapping to a resource is then fed back to the drop down options for future contributors. Submitted practices can be exported in machine-readable formats (JSON and YAML) and explored across different visual views, while keeping the respondents' original descriptions intact, capturing information necessary for attribution and credit. Hosted on GitHub Pages alongside public documentation, the platform gives communities an open, maintainable way to share, compare, and refine their interoperability practices.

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

As an ELIXIR project, the selection of resources should prioritise established ELIXIR resources wherever they provide appropriate coverage, drawing on external resources where necessary. FAIRsharing describes databases, standards and policies; bio.tools describes software tools and services; and EDAM provides ontology terms for topics, operations, data types and formats. Their coverage is complementary and may overlap, e.g., where EDAM format terms correspond to standards described in FAIRsharing. Resource selection should be driven by the content being described, with appropriate identifiers and multiple references to these sources retained where useful.

## Submission and curation workflow

Users can enter data in four ways: by filling out the questionnaire in the Data Stewardship Wizard (DSW) [@Pergl2019] and importing the output, by completing the form directly in the web interface, by loading an existing (for example where someone started a submission but did not finish) JSON practice file, or by using the "Fill it with Agent" prompt to draft a structured JSON practice file from existing project documentation. A common central JSON file supplies the reviewed dropdown options to both DSW and the web interface, ensuring consistency between submission interfaces.

When none of the listed options fit, respondents can enter free text. An LLM-assisted step suggests matching ontology or registry terms, which the user reviews before submitting. Before any new free-text terms are added to the shared options file, an administrator checks that they fit the question context—for instance, making sure a workflow step is not entered where a role is expected.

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
        C -->|Enter Free-Text Answer| D2[LLM Ontology Suggester]
        D2 -->|Review & Confirm Mapping| C
    end

    subgraph User Visualisation & Comparative Analysis
        C -->|Submit Practice Object| E1[Network Graph Visualisation]
        E1 -->|Cross-Comparison| E2[Compare with Historical Community Responses]
        E1 -->|Export Diagrams| E3[Download SVG / PNG / JSON]
    end

    subgraph Admin Validation & Feedback Loop
        C -->|Submit for Curation| F1[Admin Review & Semantic QC]
        F1 -->|Sanity Check: e.g. Role vs Process| F2[Validate Free-Text & Ontology Mappings]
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

We carried out an initial review of all 41 survey questions across the seven lifecycle stages, grouped them into seven resource categories (`database`, `tool`, `ontology`, `registry`, `individual document`, `community standard`, and `roles`), and identified candidate FAIR-enabling resources and controlled vocabularies (e.g., EDAM [@Ison2013] and Terms4FAIRskills (`T4FS`) [@LeFranc2021]) to support resource identification, terminology mapping and future dropdown suggestions (Table 1).

Table: Candidate sources for live integrations to populate questionnaire dropdowns across the seven RDM lifecycle stages.

| Lifecycle section | Target concepts | Resource types | Candidate resources for populating questionnaire dropdowns |
| :--- | :--- | :--- | :--- |
| **1. Plan** | Authoring tools, storage, validation, guidance, roles | tool, database, registry, individual document, community standard, roles | FAIRsharing (databases, standards and policies), bio.tools (software tools and services), T4FS (FAIR-related skills and competencies) |
| **2. Collect** | Object types, formats, SOPs, persistent identifiers, QA roles | ontology, tool, community standard, registry, roles | FAIRsharing (object types, databases and standards), EDAM (data types and formats), DataCite (persistent identifiers and metadata), T4FS (FAIR-related skills and competencies) |
| **3. Process** | Cleaning steps, standardisation, integrity checks, QC roles | tool, community standard, roles | FAIRsharing (community standards), EDAM (operations and formats), WorkflowHub (computational workflows), T4FS (FAIR-related skills and competencies) |
| **4. Analyse** | Analytical methods, software, reproducibility, visualisation, training | ontology, tool, registry, community standard, roles | FAIRsharing (standards, including terminologies, and databases), EDAM (operations, data types and formats), SWO (software classification and licences), bio.tools (software tools and services), ELIXIR TeSS (training resources and events), T4FS (FAIR-related skills and competencies) |
| **5. Preserve** | Repositories, backups, archiving policies, certification | database, tool, individual document, community standard, roles | FAIRsharing (repositories, standards and policies), CoreTrustSeal (repository certification), T4FS (FAIR-related skills and competencies) |
| **6. Share** | Shared objects, platforms, legal/ethical constraints, metadata | database, individual document, community standard, roles | FAIRsharing (repositories, standards and policies), DUO (data use conditions), Dublin Core (metadata terms), T4FS (FAIR-related skills and competencies) |
| **7. Reuse** | Reuse planning, standards, licences, discoverability | community standard, individual document, registry, roles | FAIRsharing (standards, databases and policies), SPDX (licence identifiers), DataCite (persistent identifiers and metadata), Schema.org (structured metadata), DUO (data use conditions), T4FS (FAIR-related skills and competencies) |

**Cross-cutting guidance:** RDMkit and the FAIR Cookbook provide complementary research data management and FAIRification guidance across all seven lifecycle stages. These resources can support contributors in identifying appropriate practices and selecting relevant tools, databases and standards, but are not themselves primary sources of controlled terms or resource identifiers for populating questionnaire dropdowns.

## Prototype implementation and GitHub-hosted deployment

We built an initial web prototype (`https://bh.bilgehan.nl/submit`) and matching DSW templates backed by the shared JSON options file, and used test responses to prototype the LLM-based term suggester and administrator review step. In the interface, users can complete submissions via direct form entry, DSW import, existing JSON upload, or the `"Fill it with Agent"` prompt, and explore submitted practices in an interactive network view.

![Self-service submission interface showing the seven-stage RDMkit lifecycle stepper, curated dropdown options, and the "Fill it with Agent" workflow.](figures/submit-interface.png)

The network visualisation frames mapped terms around the seven-stage RDMkit Data Life Cycle ring and provides switchable **Community** and **Role** views, enabling users either to compare practices across scientific domains or to inspect tools, standards, and stage responsibilities by stakeholder role (such as Data Steward or Researcher). Users can also export machine-readable records (JSON and JSON-LD) and download per-submission lifecycle diagrams in SVG, PNG, PDF, and draw.io formats. To make it easier for the community to contribute new practices and help maintain the site through pull requests, the submission, exploration, and documentation portal is deployed on GitHub Pages (`https://biocorecrg.github.io/biohackathon-community-practices-2026/` and `https://biocorecrg.github.io/biohackathon-community-practices-2026/docs/`).

![Interactive RDM Data Life Cycle network view displaying practices across the seven lifecycle stages with switchable Community and Role perspectives.](figures/network-view.png)

## Visualisation mockups and seed examples

Building on initial UI mockups for the lifecycle wheel, search bar, incomplete-section indicators, and task detail cards, the live interface integrates four curated seed communities (**Biomedicine**, **Metabolomics**, **Metagenomics**, and **Multiomics**) alongside community-contributed submissions to demonstrate cross-domain comparison and role-based exploration.

# Discussion

## Cross-project alignment

Discussions with other BioHackathon projects helped clarify our data model and integration plans:

- **Credit and recognition (Project #6):** Conversations with Project #6 highlighted three open design questions for attribution: accounting for differences in a person's role and resourcing across a project, institute, or infrastructure; allowing multiple people or roles to be attached so credit is not limited to a single team representative; _and crediting individual tasks and task components (such as specific tools used within a step) rather than only the whole submission._(I'm not sure about this bit - Nick). The platform should also ensure that integrated resources are appropriately attributed and that their reuse complies with the applicable licences, including any requirements for attribution or acknowledgement.
- **Tool registries (Project #20):** Initial discussions with `bio.tools` developers focused on pushing tool-usage information from submitted practices to the registry, specifically which tool is used in a task and at which stage of the data lifecycle. While `bio.tools` already supports `EDAM:operation`, their team noted they may adjust their data model to better capture lifecycle context.
- **Semantic framework standards (Project #3):** We checked for overlap with Project #3 and identified their group as potential contributors of community practice records.

- Discussions around interface implementation were also undertaken with various individuals, including UX experts working in other project teams. Input was also received from the ELIXIR Atlas team.

## Remaining decisions and next steps

1. **Refining the questionnaire-to-resource mapping:** Review and validate the initial mapping across all 41 questions with domain experts and ontology maintainers to confirm that the selected vocabularies, registries, and dropdown options fit each field. We have also allowed feedback in the interface for each question, for example enabling submitters to highlight missing resources that could be used to populate the dropdown selections. This review should also establish consistent rules for selecting appropriate resource identifiers, prioritising ELIXIR resources and recognising complementary coverage among registries, terminologies and other resources.
2. **Syncing with existing RDM resources:** Set up automated workflows to exchange practice records and updated vocabulary lists between GitHub, RDMkit Tool Assemblies, DSW knowledge models, and FAIRsharing. Initial discussions are underway with bio.tools, and are slightly more advanced with RDMkit and FAIRsharing.
3. **Curation rules and production setup:** Move the LLM term-suggestion step into production and agree on clear review criteria for pull requests and new dropdown options. Create an 'admin' team and agree a process to review 'free text' mappings.
4. **Broader testing and naming:** Add example practices from more domains, test the interface with data stewards, and choose a permanent name for the tool.

## Acknowledgements

We thank the BioHackathon Europe 2026 organisers, ELIXIR Europe, and the ELIXIR Interoperability Platform for supporting Project 5.

# References

```{=latex}
\AtEndDocument{%
}
```
