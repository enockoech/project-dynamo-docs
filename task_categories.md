# Task Categories

Every task is tagged with values from four controlled vocabularies: **Category**, **Subcategory**, **Task Objective**, and **Artifact Type**. The canonical labels live in `.dynamo/diversity-taxonomy.toml` in your task repo — that file is the source of truth, and every label is lowercase `snake_case` (e.g. `implement`, `debug`, `codebase`, `configuration_file`). The lists on this page are a browseable reference, not a separate vocabulary.

## Who Sets What

* **Category and Subcategory** are pre-seeded by the Dynamo team when your task repo is created — you do not set or edit them.
* **Task Objective and Artifact Type** are the two fields you fill in. Both are arrays of one or more lowercase `snake_case` labels from `.dynamo/diversity-taxonomy.toml`; assign every label that genuinely applies. Tag the task's end goal and central artifacts — not the incidental tools, helper scripts, or files used along the way.

Always pick the best-fit label(s). If nothing fits, ask in `#project-dynamo` before inventing a label. The free-form `tags` field has been removed.

---

## Category and Subcategory (Pre-seeded — For reference only)

The 16 top-level categories and their named subcategories. The Dynamo team assigns one category and one subcategory to your task when the repo is created; you do not pick these.

| # | Category | Subcategories |
| :--- | :--- | :--- |
| 1 | Software Engineering | Feature implementation; Refactoring and code modernization; Testing and quality engineering; Compilers, interpreters, and programming languages; Porting and migration; Scripting and automation; Web, API, and networking software; Version control and repository operations |
| 2 | Debugging and Repair | Runtime bug repair; Test failure repair; Build failure repair; Configuration repair; Performance debugging; Concurrency and synchronization debugging; Pipeline and orchestration debugging |
| 3 | Build, Dependency, and Release Management | Build system configuration; Dependency and lockfile resolution; CI/CD pipelines; Container builds; Cross-compilation and platform targeting; Package publishing; Release artifacts |
| 4 | Systems, Infrastructure, and Operations | OS, process, and service management; Users, permissions, and access control; Shell and environment configuration; Networking configuration; Containers and orchestration; Storage and filesystem administration; Scheduling and automation infrastructure; Logging, monitoring, and observability; Virtualization and emulation |
| 5 | Data Processing and ETL | ETL pipelines; File format parsing and serialization; Tabular transformation; Text processing; Data validation; Streaming data processing; Geospatial data processing; Media data processing |
| 6 | Data Querying and Databases | SQL querying; Analytical queries; Query optimization; Database administration; NoSQL and document stores; Graph and semantic queries |
| 7 | Data Science and Reporting | Exploratory data analysis; Statistical analysis and inference; Time-series analysis; Experiment and metrics analysis; Data visualization; Notebook and report generation; Dataset preparation for analysis |
| 8 | Machine Learning and AI | Model inference and prediction; Model evaluation and benchmarking; Feature engineering; NLP and language models; Computer vision; ML serving and deployment; Interpretability and model inspection; Unsupervised and representation learning |
| 9 | Model Training and ML Infrastructure | Training loops; Fine-tuning; Reinforcement learning; Hyperparameter tuning; Data loading and training pipelines; Checkpointing and resumption; Distributed training; Evaluation infrastructure |
| 10 | Security | Cryptography; Cryptanalysis; Authentication and authorization; Vulnerability analysis; Exploit and CTF tasks; Reverse engineering; Digital forensics; Network forensics; Security hardening |
| 11 | Scientific Computing and Domain Science | Numerical methods; Differential equations and simulation; Physics and mechanics; Chemistry and materials workflows; Biology and bioinformatics; Signal processing; Statistical modeling; Optimization and operations research |
| 12 | Mathematics and Formal Reasoning | Symbolic computation; Number theory and exact arithmetic; Computational linear algebra; Combinatorics and enumeration; Computational geometry; Algorithms and optimization theory; Formal verification |
| 13 | Hardware, Embedded, and Low-Level Systems | GPU kernels and accelerators; Embedded and firmware; RTL and digital design; DSP and signal hardware; CAD and mechanical workflows; Low-level runtime and performance |
| 14 | File and Media Operations | File search and filtering; Batch rename and organization; Archiving and compression; File format conversion; Text editing and manipulation; File permissions and metadata; Recovery and repair; Video processing; Audio and music processing; Image and design processing |
| 15 | Games, Puzzles, and Interactive Simulation | Board and card games; Puzzle solving; Game AI and strategy; World simulation; Interactive text games; Rendering and graphics |
| 16 | Regulated Knowledge Work and Business Operations | Finance and quantitative workflows; Business operations; Legal and compliance; Medical and clinical workflows; Personal-assistant productivity |

---

## Task objective (18)

Set `task_objective` in `task.toml` to an array of the labels that best describe the task's end goal. Multiple labels are allowed. Use the exact lowercase `snake_case` form as listed in `.dynamo/diversity-taxonomy.toml` (the source of truth).

* `implement`
* `fix`
* `configure`
* `analyze`
* `transform`
* `validate`
* `optimize`
* `migrate`
* `refactor`
* `test`
* `debug`
* `build_or_package`
* `deploy_or_operate`
* `recover_or_repair_artifact`
* `generate`
* `compare_or_select`
* `secure_or_harden`
* `automate_workflow`

---

## Artifact type (22)

Set `artifact_type` in `task.toml` to an array of the labels that best describe the central artifacts. Multiple labels are allowed. Use the exact lowercase `snake_case` form as listed in `.dynamo/diversity-taxonomy.toml` (the source of truth).

* `codebase`
* `single_script_or_program`
* `test_suite_or_benchmark`
* `build_system_or_package_metadata`
* `configuration_file`
* `shell_environment`
* `service_or_daemon`
* `container_or_virtual_environment`
* `database_or_structured_store`
* `dataset_or_tabular_file`
* `text_or_log_file`
* `document_or_report`
* `archive_or_compressed_artifact`
* `binary_executable_or_library`
* `media_artifact`
* `model_or_checkpoint`
* `hardware_or_firmware_artifact`
* `network_endpoint_or_protocol_artifact`
* `repository_history_or_version_control_state`
* `security_artifact`
* `mathematical_or_scientific_model`
* `generated_output_artifact`
