# ClinicalTrial-RAGwithMultiAgent
This project is submitted for Final Thesis done in JUMU as academic submission for MS in AI&amp;ML


Explainable Multi-Agent AI Framework for Clinical Trial Intelligence
A research prototype developed for the MSc Artificial Intelligence and
Machine Learning thesis:

A Human-in-the-Loop Explainable Multi-Agent AI Framework for Patient
Recruitment Optimisation in Clinical Trials using Retrieval-Augmented
Generation

This repository contains the Python implementation developed across
eleven stages (E1--E11). The work explores how clinical-trial
information can be ingested, structured, retrieved, evaluated and
coordinated through a controlled, explainable workflow with explicit
human-review gates.
Research prototype only: This repository does not implement an
operational patient-recruitment system, make patient-to-trial matches,
or determine overall patient eligibility. It is not clinically
validated and must not be used to make healthcare or recruitment
decisions.

1. Research scope
The implementation uses a fixed cohort of 10 publicly available
ClinicalTrials.gov trial records. It does not use individual patient
records or synthetic patient profiles.

The stages are organised as follows:
  Stage                   Implementation focus    Main outcome / artefact
  E1 -- Data            Ingest trial records    10 trial records
ingestion             and validate the fixed  ingested; cohort
cohort                  validation passed

  E2 -- Eligibility     Extract, classify and   106 records: 53
extraction            source-map eligibility  inclusion and 53
criteria                exclusion; all retained
source mappings; 79
flagged for human
review

  E3 -- Knowledge-base  Build the evidence      116 evidence and
construction          collection and semantic metadata documents;
retrieval capability    Sentence Transformer
all-MiniLM-L6-v2 used
for semantic retrieval

  E4 --                 Answer                  9 supported responses
Evidence-grounded       trial-information       and 1
question answering    questions using         insufficient-evidence
retrieved evidence and  outcome across 10
handle insufficient     demonstration
evidence                questions; 5 regression
checks passed

  E5 -- Retrieval       Build a retrieval       40 queries and 59 gold
evaluation            benchmark and measure   evidence mappings;
ranking/retrieval       Recall@5 94.17%, MRR@5
performance             85.83%, nDCG@5 85.62%

  E6 -- Information and Define                  12 information
governance design     patient-information     requirements, 12
requirements,           standardised
standardised            attributes, 7
attributes,             missing-data states, 10
missing-data states,    provenance fields and 7
provenance and review   human-review rules
rules                   

  E7 --                 Implement deterministic 6 principal
Eligibility-rule        criterion-level rules   deterministic rules;
evaluation                                    19/19 abstract software
tests passed

  E8 -- Consolidated    Consolidate retrieval   Consolidated validation
validation            and eligibility         evidence; no automated
validation evidence and E5-to-E7 evidence
document limitations    hand-off

  E9 -- Reproducibility Prepare component       Component contracts and
packaging             artefacts, contracts,   reproducibility
manifests and           artefacts; active
validation packages     package manifest
validation reported
29/29 entries passing

  E10 -- Central        Establish the           16/16 abstract software
Orchestrator          orchestration           tests passed; actual E7
foundation and          evaluator integration
integrate the frozen E7 demonstrated
evaluator               
E11 -- Multi-agent    Coordinate five         18/18 abstract software
workflow              specialised             tests passed; 3
deterministic software  workflows paused for
agents through a        human review; 3 invalid
controlled workflow     tasks rejected; all 6
started tasks recorded
terminal audit events
The figures above describe the implementation and tests reported in the
thesis. They are not measures of clinical accuracy, patient eligibility
accuracy or recruitment effectiveness.
2. High-level architecture
The implementation progresses from trial-level information processing to
controlled workflow orchestration:
1. Data foundation (E1--E2): trial ingestion, eligibility
   extraction, classification and source mapping.
2. Evidence processing (E3--E5): knowledge-base construction,
   semantic retrieval, evidence-grounded question answering and
   retrieval benchmarking.
3. Information governance and rule evaluation (E6--E7):
   patient-information requirements, standardisation, missing-data
   handling, provenance, human-review rules and deterministic
   criterion-level evaluation.
4. Validation and packaging (E8--E9): consolidation of validation
   evidence, component contracts and reproducibility artefacts.
5. Workflow orchestration (E10--E11): a Central Orchestrator and a
   controlled five-agent workflow with validation, human-review routing
   and audit events.
E11 agent responsibilities
The E11 workflow uses five specialised software agents coordinated
through a central workflow:
- Protocol intelligence
- Evidence retrieval
- Eligibility reasoning
- Verification and governance
- Explainability
The agents are deterministic software components, not autonomous LLM
agents. E11 invokes the actual frozen E7 evaluator. Other agent routes
use controlled abstract inputs or fixtures. The live E3 retrieval
component is not integrated into E11.
3. Technology and development environment
The thesis describes the following development approach:
- Language: Python
- Primary development and execution environment: Google Colab
- Semantic embedding model: Sentence Transformers
  all-MiniLM-L6-v2
The implementation was developed incrementally across notebooks and
validation artefacts. Exact package versions and hardware requirements
should be taken from the environment/configuration files included with
the uploaded code, rather than inferred from this README.
4. Repository contents
The code should be organised so that each implementation stage and its
supporting artefacts can be identified. A suggested layout is shown
below; replace the example filenames with the actual filenames in this
repository before publishing.
.
├── README.md
├── requirements.txt              # Include only verified dependencies/versions
├── E1_Data_Ingestion/
├── E2_Eligibility_Extraction/
├── E3_Knowledge_Base_Retrieval/
├── E4_Evidence_Grounded_QA/
├── E5_Retrieval_Evaluation/
├── E6_Information_Governance/
├── E7_Eligibility_Rule_Evaluation/
├── E8_Consolidated_Validation/
├── E9_Reproducibility_Packaging/
├── E10_Central_Orchestrator/
├── E11_Multi_Agent_Workflow/
└── docs/                         # Optional architecture and evaluation notes
Keep generated datasets, benchmark judgements, manifests and validation
outputs clearly separated from source code. Include only artefacts that
can be shared and redistributed.
5. Running the implementation
The research was developed primarily in Google Colab. The exact
execution commands depend on the notebook and script filenames included
in the repository.

Recommended execution approach:
1. Clone or download the repository.
2. Open the relevant stage notebook in Google Colab, or configure a
   compatible local Python environment.
3. Review the notebook's input paths and configuration values.
4. Make the permitted public trial data and supporting input artefacts
   available at the expected paths.
5. Execute the stages in their documented order, where dependencies
   apply.
6. Retain generated outputs and validation reports so that results can
   be traced to the corresponding stage.
Important: E1--E11 represent the research development stages. They
should not be assumed to form a single end-to-end executable
application. The thesis records specific component integrations and
boundaries; for example, E10 integrates the actual E7 evaluator, while
E11 uses abstract evidence fixtures rather than a live E3 retrieval
integration.

Before publishing, add the actual notebook/script entry points and any
required commands here. Do not publish guessed commands or dependency
versions.
6. Evaluation summary
Selected results reported in the thesis include:
- E1: 10 trial records ingested; no missing or unexpected trial
  identifiers and no ingestion failures.
- E2: 106 eligibility records extracted and classified; 79 flagged
  for human review.
- E3: 116 knowledge-base documents created; 12 retrieval smoke
  queries returned evidence.
- E4: 9 supported answers and 1 insufficient-evidence outcome
  across 10 questions.
- E5: 40-query benchmark with 59 gold evidence mappings;
  Precision@1 77.50%, Recall@5 94.17%, MRR@5 85.83% and nDCG@5 85.62%.
- E7: 19/19 abstract software tests passed.
- E10: 16/16 abstract software tests passed.
- E11: 18/18 abstract software tests passed; 3 workflows paused
  for human review and 3 invalid tasks rejected.
Retrieval evaluation used manually prepared queries and partial
relevance judgements. E7 tests used abstract fixtures. These results
demonstrate software behaviour within the defined research scope; they
do not establish clinical validity or performance on real patient
records.
7. Important limitations
The following capabilities were not implemented or demonstrated in
this research:
- Ingestion or processing of individual patient records.
- Synthetic patient-profile generation.
- Patient-to-trial matching.
- Overall patient eligibility assessment or a clinical eligibility
  decision.
- Integration with Electronic Health Record (EHR) or OMOP systems.
- Clinical validation or evaluation against patient-level ground
  truth.
- Measurement of recruitment efficiency or clinical outcomes.
- Autonomous LLM-agent behaviour or autonomous clinical reasoning.
- Live E3 retrieval integration within the E11 workflow.
- Human-review approval and workflow resumption after a review pause.
E11 demonstrates a workflow pause for human review. Approval and
resumption after review are outside the implemented scope. E8 also
documents that there is no automated E5-to-E7 evidence hand-off.
8. Responsible use
This repository is provided for academic research, software
experimentation and reproducibility. It is not a medical device or a
clinical decision-support tool. Outputs must not be interpreted as
patient eligibility decisions or used to select, exclude or prioritise
real patients for clinical trials.

Any future extension involving patient data or clinical workflows would
require appropriate governance, privacy and security controls, clinical
oversight, validation and regulatory assessment.
9. Reproducibility and citation
The thesis reports the use of manifests and SHA-256 checks to verify
packaged artefact integrity. E11's final output package passed
verification for all 18 manifest entries. E9 and E10 package checks were
also reported as passing for their respective manifests.

For academic citation, please cite the associated MSc thesis. Add the
final bibliographic citation here once the institution, award year and
repository details have been confirmed.
10. License and data
No license is implied by this README. Add a LICENSE file only after
deciding which license applies to the code and confirming that all
included third-party materials permit redistribution.

The research cohort is based on publicly available ClinicalTrials.gov
trial information. Check the applicable source terms and cite the source
when redistributing any trial-derived data. Do not commit credentials,
access tokens, private data or files that you are not authorised to
share.
