
# Exa-AToW Workflow Ontology

## Overview

The **Exa-AToW Workflow Ontology** provides a semantic framework for describing scientific workflows, execution requirements, execution environments, provenance, workflow properties, and interoperability across heterogeneous Workflow Management Systems (WMS).

It is designed as a **WMS-neutral pivot model**: a workflow written for one WMS (first use case: CWL) is instantiated as a knowledge graph using neutral concepts, so that it can be understood, queried, and re-expressed in another WMS. Language-specific constructs live in separate **adapter modules** (e.g. the CWL extension).

The ontology extends and aligns with established semantic web standards, including:

- **W3C PROV-O** for provenance representation
- **WF4EVER** ontologies (`wfdesc` and `wfprov`) for workflow description and provenance
- A workflow property framework inspired by **Suter et al. (2026)** for describing workflow design and execution characteristics

The ontology is designed to support reproducibility, interoperability, FAIR workflows, and the semantic characterization of complex computational pipelines.

**Current version:** 0.2.0

---

## Resources

### Ontology Files (Turtle)

| Module | File | Namespace prefix |
|---|---|---|
| Core ontology | https://w3id.org/Exa-AToW/exato-wf.ttl | `exato-wf:` |
| CWL extension | https://w3id.org/Exa-AToW/exato-wf-cwl.ttl | `exato-wf-cwl:` |
| Example (CWL workflow + run) | `examples/example-cwl-1st-workflow.ttl` | — |
| Example (HPC placement + run) | `examples/example-hpc-run.ttl` | — |

The core ontology references the Exa-AToW HPC ontology (`hpc:`) without importing it: loading `exato-wf.ttl` does not load the HPC ontology. Data describing HPC machines or runs should also load https://w3id.org/Exa-AToW/hpc/hpc.ttl (which imports hpc-core.ttl).

### Documentation

https://cnherrera.github.io/Exa-AToW_onto/workflow_ontology/docs/index-en.html

https://logistica-dev.github.io/exa-atow-ontologies/workflow_ontology/docs/index-en.html

---

## Main Objectives

The ontology aims to:

- Provide a common semantic representation for scientific workflows
- Enable interoperability across multiple workflow management systems
- Allow a workflow defined in one WMS to be re-expressed in another, through a WMS-neutral layer
- Capture execution provenance and workflow lifecycle information
- Describe workflow architecture and execution properties
- Support FAIR workflow practices and metadata enrichment
- Facilitate reproducibility and workflow sharing

---

## Architecture

The ontology is organized in three layers:

| Layer | Describes | Main classes | Aligned with |
|---|---|---|---|
| **Plan** (prospective) | What should happen | `Process` (`Workflow`, `CommandLineTool`, `ExpressionTool`, `AbstractOperation`), `WorkflowStep`, `Parameter`, `DataLink`, `ExecutionRequirement` | `wfdesc:Process`, `prov:Plan`, `prov:Role` |
| **Run** (retrospective) | What did happen | `ProcessRun` (`WorkflowRun`, `StepRun`, `Job`), `DataArtifact`, `ResourceMeasurement`, `ExecutionStatus` | `wfprov:ProcessRun`, `prov:Activity`, `prov:Entity` |
| **WMS adapters** | Language-specific constructs | e.g. `CWLWorkflow`, `DockerRequirement`, `ResourceRequirement` | Official language vocabularies (e.g. `cwl:`) |

Plan and run classes are declared **disjoint**: a workflow step is a description, never an execution. A run is linked to the plan it executed with `exato-wf:isRunOf`.

Adapters **specialize** neutral terms instead of duplicating them (e.g. a CWL `DockerRequirement` is a neutral `Container`), so a tool that only knows the core ontology can read a graph produced from any WMS.

---

## Key Features

### Workflow Modeling

Represents workflows, workflow steps, sub-workflows, tools, dependencies, and execution logic, including:

- Reusable processes (workflows, command-line tools, expression tools, abstract operations) and the steps that use them
- Step input/output ports mapped to the parameters of the executed process
- Reified data links between parameters, with merge and pick-value methods for multiple sources
- Parallelism (scatter / map) with dot-product and cross-product combinations
- Conditional steps
- Command-line construction (ordered base command, arguments, input bindings) and output collection

### Execution Requirements

Describes, in WMS-neutral terms, what a step needs to run:

- Compute resources (cores, memory, disk, GPUs, walltime, nodes, MPI processes) with canonical units
- Software environments: containers, Conda environments, HPC environment modules, package lists
- Environment variables, working-directory staging, network access, caching policy
- Required engine capabilities (scatter, sub-workflows, conditionals, inline expressions...), so that a translator can check whether a target WMS supports them

Requirements can be mandatory (`hasExecutionRequirement`) or advisory (`hasExecutionHint`).

### Execution Tracking

Describes execution environments such as:

- Local machines
- HPC infrastructures
- Cloud platforms
- Containers and virtualized environments

It also models execution status, runtime metadata, and execution provenance at three levels of granularity (workflow run, step run, job), including exit codes, scheduler job identifiers, rendered command lines, and measured resource usage (memory, CPU time, energy).

### Parameter and Data Representation

Supports semantic descriptions of:

- Input and output parameters
- Data types (primitives, arrays, records, enumerations, optional values)
- Data formats as IRIs from community vocabularies (e.g. EDAM)
- Secondary files
- Data artifacts and intermediate products (files, directories, values, ordered collections)
- Storage and transport mechanisms

### Cross-WMS Interoperability

Designed to bridge heterogeneous workflow systems by providing a common semantic layer for workflow description and execution metadata:

- A WMS-neutral core, specialized by per-language adapter modules
- Identification of the source language (CWL, Nextflow, Snakemake, WDL, Galaxy, Airflow, Parsl, AiiDA...) and of the languages and capabilities supported by each engine
- Embedded code (conditions, value expressions, expression tools) is stored with its language, so non-portable parts can be detected instead of silently lost

### Workflow Property Framework

Captures workflow design and execution characteristics including:

- Granularity
- Modularity
- Flow type
- Coupling
- Data management strategies
- Execution patterns

These properties can describe a workflow or a workflow engine.

This component is based on the framework proposed by:

> Suter, F., et al. (2026). *Future Generation Computer Systems*  
> DOI: https://doi.org/10.1016/j.future.2025.107974

### Provenance Integration

Provides native integration with PROV-O concepts to support:

- Data lineage
- Activity tracing
- Agent attribution
- Reproducibility tracking

The parameter each data artifact was bound to in a given run is recorded with the standard PROV qualified pattern (`prov:qualifiedUsage` / `prov:qualifiedGeneration` with `prov:hadRole`).

### FAIR Workflow Support

Includes metadata structures that facilitate:

- **Findability**
- **Accessibility**
- **Interoperability**
- **Reusability**

of workflows and workflow-related resources.

---

## Ontology Alignment

The Exa-AToW Workflow Ontology aligns with community standards to maximize semantic interoperability and reuse.

### Integrated Standards

| Standard | Purpose |
|---|---|
| **PROV-O** | Provenance modeling |
| **WF4EVER (`wfdesc`)** | Workflow structure description |
| **WF4EVER (`wfprov`)** | Workflow execution provenance |
| **PAV** | Authoring and creation metadata |
| **Suter et al. framework** | Workflow property characterization |
| **CWL vocabulary (`cwl:`)** | Mapping of the CWL extension (via `skos:exactMatch` / `skos:closeMatch`) |
| **Exa-AToW HPC ontology (`hpc:`)** | Referenced by the core (not imported): supercomputers, partitions, node types, installed software and storage |

The ontology extends these standards with additional concepts required for modern scientific workflow ecosystems. External properties are specialized through local subproperties; their domains and ranges are never redefined.

Links to domain ontologies (e.g. EMMO, OSMO, EDAM) are provided through open properties such as `targetsMaterial`, `targetsScientificConcept`, `usesScientificMethod`, `implementsOperation`, and `hasFormat`.

### Alignment Diagram

Conceptual structure of the Exa-AToW Workflow Ontology illustrating alignments with **PROV-O** and **WF4EVER**.


[![Exa-AToW Workflow Ontology Alignement](docs/img/exaatow_workflow_ontology.svg)](https://raw.githubusercontent.com/cnherrera/Exa-AToW_onto/main/workflow_ontology/docs/img/exaatow_workflow_ontology.svg)

🔍 **[Open the diagram full size](https://raw.githubusercontent.com/cnherrera/Exa-AToW_onto/main/workflow_ontology/docs/img/exaatow_workflow_ontology.svg)** (SVG: zoom with Ctrl/Cmd + without losing quality)


---

## Ontology Structure

The ontology includes conceptual modules for:

- Workflow definitions (processes, steps, parameters, data links)
- Execution requirements
- Workflow executions (workflow runs, step runs, jobs)
- Workflow steps and dependencies
- Execution environments
- Data entities and parameters
- Provenance information
- Workflow properties
- Scientific context
- FAIR metadata support

### Ontology Overview Diagram

[![Exa-AToW Workflow Ontology Flowchart](docs/img/exaatow_workflow_ontology_full.svg)](https://raw.githubusercontent.com/cnherrera/Exa-AToW_onto/main/workflow_ontology/docs/img/exaatow_workflow_ontology_full.svg)

🔍 **[Open the diagram full size](https://raw.githubusercontent.com/cnherrera/Exa-AToW_onto/main/workflow_ontology/docs/img/exaatow_workflow_ontology_full.svg)** (SVG: zoom with Ctrl/Cmd + without losing quality)


---

## CWL Extension

The CWL extension (`exato-wf-cwl`) allows Common Workflow Language documents (v1.0–v1.2) to be instantiated as knowledge graphs and regenerated from them. It covers:

- `Workflow`, `CommandLineTool`, `ExpressionTool`, `Operation`, workflow steps and step inputs/outputs
- All standard requirements and hints (`DockerRequirement`, `ResourceRequirement`, `SoftwareRequirement`, `EnvVarRequirement`, `InitialWorkDirRequirement`, feature requirements, `ToolTimeLimit`, `NetworkAccess`, `WorkReuse`, ...)
- The cwltool extensions `MPIRequirement` and `CUDARequirement`, relevant for HPC
- CWL runtime `File` and `Directory` objects

The header of the extension file contains a complete mapping table from CWL keywords to ontology terms.

---

## HPC Integration

The core ontology links runs directly to the Exa-AToW HPC ontology (`https://w3id.org/Exa-AToW/hpc#`). It only declares the HPC terms it uses and does not import the HPC ontology, so workflows that do not use HPC stay lightweight; load `hpc.ttl` together with HPC data.

The links are in the run layer, where each one has a concrete data source when runs are captured on the HPC system:

| Property | Meaning | Typical source |
|---|---|---|
| `ranOnSupercomputer` | Supercomputer where the run executed | Machine where the job was submitted |
| `ranInPartition` | Scheduler partition | Slurm accounting (`sacct`) |
| `ranOnNodeType` | Node configuration | `sacct` node list, matched to HPC node types |
| `loadedSoftwareVersion` | Installed software version (module) loaded | `module list` in the job |
| `storedOn` | Storage space where an output was written | Output paths (`$SCRATCH`, `$WORK`...) |

An `hpc:Supercomputer` is also an `exato-wf:HPCEnvironment`, so it can be used directly as the execution environment of a run. Requested placement (partition, QoS, account) is not modelled in the plan layer, because workflow definitions such as CWL do not contain it.

---

## Example Use Cases

The ontology can support:

- Scientific workflow catalogues
- Workflow reproducibility platforms
- HPC and cloud workflow tracking, including the partition, node type and software modules used by each run
- Provenance-aware workflow repositories
- FAIR workflow assessment systems
- Cross-platform workflow interoperability and translation
- Workflow analytics and characterization

---

## Changes in Version 0.2.0

Version 0.2.0 introduces breaking changes:

- `WorkflowStep` is no longer a `prov:Activity`. Executions are now `ProcessRun` / `WorkflowRun` / `StepRun` / `Job`.
- `consumes`, `produces` and `wasGeneratedBy` now link data artifacts to **runs**, not steps. Data from v0.1 using them on steps must be migrated.
- Data links are reified (`DataLink` with `hasSource` / `hasSink`); `connectsTo` is inferred from them.
- `Container` and `CondaEnvironment` are now software environments and execution requirements.
- The CWL extension has a new persistent namespace (`https://w3id.org/Exa-AToW/exato-wf-cwl.ttl#`) and no longer duplicates core properties.
- Renamed v0.1 terms (`Execution`, `isExecutionOf`, `hasExecution`, `usedInStep`, `parameterType`, `parameterFormat`, `fileFormat`, `commandLine`) are kept as deprecated aliases.

The full changelog is in the header of each ontology file.

---

## Citation

If you use the Exa-AToW Workflow Ontology in your work, please cite the related publications and ontology repository.

---

## Repository

https://github.com/logistica-dev/exa-atow-ontologies

---

## License

CC-BY 4.0

---

## Contact

For questions, issues, or contributions, please use the repository issue tracker:

https://github.com/logistica-dev/exa-atow-ontologies/issues
