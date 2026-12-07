## 1. Definition of the Software Development Life Cycle

The Software Development Life Cycle (SDLC) describes the complete process through which a software product is conceived, specified, designed, developed, deployed, operated, maintained, and eventually retired.

Its purpose is to establish an organized framework for transforming identified requirements into an operational software product while controlling development activities, resources, technical risks, and quality.

It is important to distinguish between two related concepts:

- **Software life cycle:** The complete existence of a software product, from its initial conception to its retirement.
    
- **Software life cycle model:** A representation of how development activities and lifecycle stages are structured and coordinated.
    

A lifecycle model determines how activities are distributed and when they occur. Depending on the selected approach, activities may be performed sequentially, concurrently, or iteratively.

**Reference:** Sommerville (2016), _Software Engineering_, 10th Edition, Chapter 2, §§2.1–2.2.

## 2. Objectives of the SDLC

The SDLC provides a framework for organizing software production and achieving the following objectives:

|Objective|Purpose|
|---|---|
|Process organization|Define development activities, responsibilities, and expected deliverables.|
|Project control|Facilitate planning, resource allocation, and progress monitoring.|
|Quality management|Integrate verification, validation, and quality assurance into development.|
|Risk management|Identify technical and organizational problems before they compromise the project.|
|Traceability|Maintain relationships between requirements, implementation, and verification results.|
|Software evolution|Provide mechanisms for maintaining and adapting the product throughout its lifetime.|

## 3. Main Phases of the Software Development Life Cycle

A generic SDLC can be represented through eight principal stages. This classification is an organizational model rather than a mandatory sequence prescribed for every project.

### 3.1. Planning and Feasibility Analysis

Establishes the project's objectives, scope, resources, and justification. The development organization evaluates technical feasibility, expected costs, available resources, and potential risks.

**Main deliverable:** Feasibility assessment and preliminary project plan.

### 3.2. Requirements Analysis and Specification

Identifies stakeholder needs and translates them into documented functional and non-functional requirements. The purpose is to establish what the system must accomplish and under which constraints it must operate.

**Main deliverable:** Software Requirements Specification (SRS) or equivalent requirements documentation.

### 3.3. Software Design

Defines the technical organization of the proposed solution. Architectural decisions, database structures, interfaces, and component responsibilities are established during this stage.

**Main deliverable:** Software architecture and design specifications.

### 3.4. Implementation and Construction

Transforms the design into executable software through programming, component development, configuration, and integration of external libraries and services.

**Main deliverable:** Source code and implemented software components.

### 3.5. Verification and Validation

Evaluates whether the developed system conforms to its specifications and satisfies its intended purpose.

Verification examines whether the software has been built according to specified requirements. Validation determines whether the resulting product meets actual stakeholder needs.

Testing techniques include unit testing, integration testing, system testing, and acceptance testing.

**Main deliverable:** Test results, defect records, and validation evidence.

### 3.6. Deployment and Release

Introduces the validated software into its operational environment. This includes installation, configuration, database migration, release preparation, and operational verification.

**Main deliverable:** Deployed software and release documentation.

### 3.7. Operation and Maintenance

Covers the operational use of the system and the modifications required throughout its useful life. Maintenance includes defect correction, environmental adaptation, functionality improvements, and preventive modifications.

**Main deliverable:** Updated software versions and maintenance records.

### 3.8. Retirement and Disposal

Marks the end of the product's operational life. It involves planning the transition to replacement systems, preserving or migrating necessary information, disabling integrations, and decommissioning infrastructure.

**Main deliverable:** Retirement documentation and archived information.

## 4. Lifecycle Representation

The following Mermaid diagram represents the relationship between the principal lifecycle stages, including the possibility of returning to earlier activities when requirements or technical conditions change.

```mermaid
flowchart TD
    A["Planning and Feasibility"] --> B["Requirements Analysis"]
    B --> C["Software Design"]
    C --> D["Implementation"]
    D --> E["Verification and Validation"]
    E --> F["Deployment and Release"]
    F --> G["Operation and Maintenance"]
    G --> H["Retirement and Disposal"]

    E -. "Defects or design changes" .-> C
    G -. "New or modified requirements" .-> B
```

This representation should not be interpreted as a universal development methodology. It illustrates the general organization of lifecycle activities.

## 5. Fundamental Software Process Activities

Sommerville (2016, Chapter 2, §2.2, pp. 54–61) identifies four fundamental activities common to software processes:

|Activity|Description|
|---|---|
|Software specification|Defines the required functionality and operational constraints.|
|Software development|Transforms the specification into an executable software system through design and implementation.|
|Software validation|Evaluates whether the system satisfies its specification and customer requirements.|
|Software evolution|Modifies existing software to accommodate changing requirements and operational conditions.|

These activities are broader than individual SDLC phases. For example, software development encompasses design and implementation, while software evolution includes modifications throughout the operational lifetime.

Their organization depends on the selected development model. A waterfall approach structures them predominantly in sequence, whereas incremental development allows them to overlap and recur.
``` mermaid 

flowchart TD
    A["Software Specification"] --> B["Software Development"]
    B --> C["Software Validation"]
    C --> D["Software Evolution"]
    D -.->|"Changing requirements"| A
    
```

## 6. Cross-Cutting Engineering Activities

Certain activities extend across multiple lifecycle stages instead of belonging exclusively to one phase.

|Activity|Responsibility|
|---|---|
|Project management|Planning, coordination, estimation, and progress monitoring.|
|Configuration management|Control of source-code versions, dependencies, and modifications.|
|Quality assurance|Monitoring compliance with established quality requirements and processes.|
|Risk management|Identification and treatment of technical and organizational risks.|
|Documentation|Recording requirements, architectural decisions, implementation details, and operational procedures.|
|Security management|Incorporation of security controls throughout the software lifecycle.|

These activities provide continuity and control during software development and operation.

## 7. International Lifecycle Standard

The international reference for software lifecycle processes is **ISO/IEC/IEEE 12207**.

Its latest published edition, ISO/IEC/IEEE 12207:2026 (Edition 2, published April 2026), establishes a common framework covering the acquisition, supply, development, operation, maintenance, and disposal of software products and services.

An important characteristic of this standard is that it does not prescribe a particular development methodology or lifecycle model. Instead, it provides processes and activities that organizations can organize according to their projects.

It also recognizes that lifecycle processes can be applied concurrently, iteratively, recursively, and incrementally.

[ISO/IEC/IEEE 12207:2026 — Official standard information](https://www.iso.org/standard/90219.html)