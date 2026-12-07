---
tags:
  - attributes
  - characteristics
  - quality_models
---
## 1. Concept of Software Quality

Software quality refers to the degree to which a software product satisfies established requirements, meets stakeholder needs, and performs appropriately within its intended operational environment.

Quality is not exclusively determined by whether a program executes correctly. A system can implement every requested function and still be considered deficient because it responds too slowly, exposes confidential information, fails under concurrent workloads, or becomes difficult to maintain.

Ian Sommerville (2016), Chapter 24, §24.1, pp. 703–705, emphasizes that software quality must be evaluated through both functional behavior and non-functional characteristics.

A fundamental distinction exists between:

|Concept|Meaning|
|---|---|
|Functional quality|Whether the software provides the required functionality and produces correct results.|
|Non-functional quality|How effectively the system performs its functions, considering characteristics such as performance, reliability, security, and maintainability.|

These dimensions are complementary. Correct functionality does not compensate for inadequate security or operational reliability.

### 1.1. Quality as fitness for purpose

Software quality must be evaluated according to the system's intended purpose and the expectations of its stakeholders.

For example, consider two systems:

1. A banking application must prioritize transaction correctness, confidentiality, integrity, availability, and traceability.
2. A video game may place greater emphasis on responsiveness, performance efficiency, interaction capability, and compatibility with supported hardware.

Both systems require quality engineering, but their quality priorities are different. Consequently, quality cannot be represented by a universal characteristic or a single numerical value applicable to every software product.

## 2. Quality Attributes, Characteristics, and Metrics

These three concepts are closely related but represent different levels of quality evaluation.

**Quality attributes:** Properties used to describe the quality of a software product. Examples include reliability, performance, security, and maintainability.

**Quality characteristics:** Generalized categories that organize related quality attributes within a quality model. They establish a common vocabulary for specifying and evaluating software quality.

**Quality metrics:** Quantitative measures used to evaluate a particular characteristic or property.

Their relationship can be represented as follows:

```mermaid
flowchart TD
    A["Software Quality"]
    B["Quality Model"]
    C["Quality Characteristics"]
    D["Subcharacteristics"]
    E["Metrics"]
    F["Quality Requirements and Evaluation"]

    A --> B --> C --> D --> E --> F
```

Consider reliability as an example:

|Level|Example|
|---|---|
|Characteristic|Reliability|
|Subcharacteristic|Availability|
|Metric|Percentage of scheduled operating time during which the service is accessible.|
|Quality requirement|The production service shall maintain at least 99.9% monthly availability, excluding scheduled maintenance.|

The characteristic establishes what must be evaluated, the metric establishes how it is measured, and the requirement defines the acceptable threshold.

This distinction is fundamental: identifying a quality characteristic does not automatically establish how much of that characteristic a particular system must achieve.

## 3. ISO/IEC 25010:2023 — Product Quality Model

### 3.1. Introduction

The ISO/IEC 25010 standard belongs to the SQuaRE (Systems and Software Quality Requirements and Evaluation) family of international standards.

Its purpose is to provide a structured model for specifying, measuring, and evaluating the quality of software and ICT products.

The current edition, **ISO/IEC 25010:2023**, establishes nine principal product quality characteristics, each divided into more specific subcharacteristics.

The model can be applied throughout the software lifecycle, particularly during requirements specification, architectural design, testing, quality assurance, and product evaluation.

**Source location:** ISO/IEC 25010:2023, Clause 4.1, p. 9; Clause 4.2, p. 10.

### 3.2. The nine quality characteristics

#### 1. Functional Suitability

The degree to which a product provides functions that satisfy the stated and implied needs of its intended users.

Its subcharacteristics are:

- **Functional completeness:** Coverage of all specified tasks and user objectives.
- **Functional correctness:** Accuracy of the results produced by the system
- **Functional appropriateness:** Ability of the provided functionality to facilitate task completion without unnecessary operations.

For example, a banking application must calculate account balances correctly, execute supported transaction types, and provide the necessary operations without introducing irrelevant steps.

#### 2. Performance Efficiency

The ability of the software to provide its functions within specified time and throughput requirements while using resources appropriately.
Its subcharacteristics are:
- **Time behaviour:** Response times and processing throughput.
- **Resource utilization:** Consumption of CPU, memory, storage, network capacity, and other resources.
- **Capacity:** Maximum operational limits, such as concurrent users, stored records, or transaction volume.
A web application that must support 5,000 concurrent users should be evaluated under that expected workload rather than only under individual usage.

#### 3. Compatibility

The ability of a software product to exchange information with other products and operate within a shared technological environment.
Its subcharacteristics are:
- **Co-existence:** Ability to operate alongside other products without negatively affecting their functionality.
- **Interoperability:** Ability to exchange information and make effective use of the exchanged information.
For example, an academic management system must interoperate with the university's authentication service and financial management application.

#### 4. Interaction Capability

The ability of a product to support interaction between specified users and the system through its interfaces.
The 2023 edition uses _interaction capability_ instead of the previous model's general product-quality characteristic called _usability_.
Its subcharacteristics are:

- **Appropriateness recognizability:** Users can recognize whether the product's functions are appropriate for their needs.
- **Learnability:** Users can learn to operate its functions within the required time.
- **Operability:** Functions and controls support effective operation.
- **User error protection:** Mechanisms prevent or reduce incorrect operations.
- **User engagement:** Presentation and interaction encourage appropriate continued use.
- **Inclusivity:** The product accommodates users from different backgrounds.
- **User assistance:** The product supports users with different capabilities and accessibility requirements.
- **Self-descriptiveness:** The interface provides sufficient information to make its functions and operation understandable.
For example, an application that provides clear validation messages, keyboard navigation, accessible controls, and confirmation before irreversible transactions demonstrates several of these properties.

#### 5. Reliability

The ability of a product to perform its specified functions under specified conditions for a defined period without interruptions or failures.
Its subcharacteristics are:
- **Faultlessness:** Performance of specified functions without faults during normal operation.
- **Availability:** Accessibility and operational readiness when required.
- **Fault tolerance:** Ability to continue functioning despite hardware or software faults.
- **Recoverability:** Ability to restore affected data and return to the desired operational state after a failure.
A distributed financial system that continues processing transactions despite an individual server failure demonstrates fault tolerance.

#### 6. Security

The ability of a product to protect information and data against unauthorized access, modification, deletion, and malicious attacks.
Its subcharacteristics are:
- **Confidentiality:** Information is accessible only to authorized entities.
- **Integrity:** Information and system states are protected against unauthorized modification or deletion.
- **Non-repudiation:** Evidence exists to establish that specific actions or events occurred.
- **Accountability:** Actions can be uniquely associated with the entities responsible for them.
- **Authenticity:** The identity of a user, resource, or entity can be verified.
- **Resistance:** The product can sustain operations while under malicious attack.
These characteristics are particularly significant in banking systems, healthcare applications, and platforms handling confidential information.

#### 7. Maintainability

The ability of a software product to be modified effectively and efficiently by its intended maintainers.
Its subcharacteristics are:
- **Modularity:** Changes to one component have limited effects on other components.
- **Reusability:** Components can be reused in other systems or software assets.
- **Analysability:** Developers can identify defects, understand the impact of changes, and determine which components require modification.
- **Modifiability:** Changes can be implemented without introducing defects or degrading existing quality.
- **Testability:** The system supports the design and execution of objective tests.
Maintainability is strongly influenced by architectural organization, cohesion, coupling, documentation, and coding practices.

#### 8. Flexibility

The ability of a software product to adapt to changing requirements, operating environments, and contexts of use.
Its subcharacteristics are:
- **Adaptability:** Ability to operate in different hardware, software, and operational environments.
- **Scalability:** Ability to accommodate increasing or decreasing workloads.
- **Installability:** Ability to be installed and uninstalled effectively.
- **Replaceability:** Ability to replace another specified product performing the same purpose within the same environment.
For example, a cloud application that can increase its processing capacity as demand grows demonstrates scalability.

#### 9. Safety

The ability of a product to avoid conditions that could endanger human life, health, property, or the environment under defined circumstances.
Its subcharacteristics are:
- **Operational constraint:** Restriction of system operation to safe conditions when hazards arise.
- **Risk identification:** Ability to identify events or operations that could expose people, property, or the environment to unacceptable risks.
- **Fail safe:** Ability to enter or return to a safe operating condition following a failure.
- **Hazard warning:** Ability to provide warnings about unacceptable operational risks.
- **Safe integration:** Ability to preserve safety during and after integration with other components.
Safety is especially important in medical software, industrial control systems, aviation systems, and other safety-critical applications.

**Primary standard:** ISO/IEC 25010:2023, Clause 3, pp. 1–9, and Clause 4.1, p. 9.

### 3.3. ISO/IEC 25010:2023 — Quality Model Diagram

```mermaid
flowchart TD
    A["ISO/IEC 25010:2023<br/>PRODUCT QUALITY"]

    A --> B["Functional Suitability"]
    A --> C["Performance Efficiency"]
    A --> D["Compatibility"]
    A --> E["Interaction Capability"]
    A --> F["Reliability"]
    A --> G["Security"]
    A --> H["Maintainability"]
    A --> I["Flexibility"]
    A --> J["Safety"]

    B --> B1["Completeness / Correctness / Appropriateness"]
    C --> C1["Time Behaviour / Resource Utilization / Capacity"]
    D --> D1["Co-existence / Interoperability"]
    E --> E1["Learnability / Operability / Inclusivity<br/>Error Protection / User Engagement / Assistance"]
    F --> F1["Faultlessness / Availability / Fault Tolerance / Recoverability"]
    G --> G1["Confidentiality / Integrity / Non-repudiation<br/>Accountability / Authenticity / Resistance"]
    H --> H1["Modularity / Reusability / Analysability<br/>Modifiability / Testability"]
    I --> I1["Adaptability / Scalability<br/>Installability / Replaceability"]
    J --> J1["Operational Constraint / Risk Identification<br/>Fail Safe / Hazard Warning / Safe Integration"]
```

The diagram presents the nine characteristics and summarizes their associated subcharacteristics. It is a conceptual representation of the ISO model.

## 4. Quality-in-Use Model — ISO/IEC 25019:2023

An important distinction exists between the intrinsic quality properties of a software product and the quality experienced by stakeholders when using it.

ISO/IEC 25010:2023 addresses product quality, while its companion standard, **ISO/IEC 25019:2023**, establishes a quality-in-use model.

Quality in use evaluates the extent to which a product or system, within a specified context, satisfies stakeholder needs and produces beneficial outcomes.

The model defines three principal characteristics:

|Characteristic|Meaning|Subcharacteristics|
|---|---|---|
|Beneficialness|Benefits resulting from using the product or system.|Usability, accessibility, suitability.|
|Freedom from risk|Reduction of potential adverse consequences associated with use.|Freedom from economic risk, environmental and societal risk, health risk, and human life risk.|
|Acceptability|Favorable human response when accepting or using a product or system.|Experience, trustworthiness, compliance.|

The distinction becomes important when a technically correct product fails to provide adequate value in its real operating environment.

For example, an application may satisfy its functional requirements but remain difficult to use for its intended users. Its product characteristics may be adequate while its quality in use is deficient.

Quality in use therefore considers the actual context, including the users, their objectives, their environment, and the consequences of using the system.

**Source location:** ISO/IEC 25019:2023, Clause 3.2, _Quality-in-use characteristics and sub-characteristics_.

[Official ISO/IEC 25019:2023 page](https://www.iso.org/standard/78177.html).

## 5. Classical Software Quality Models

Before the introduction of the modern ISO SQuaRE framework, several models attempted to organize software quality into identifiable characteristics and measurable criteria.

Two particularly influential models are McCall's and Boehm's.

### 5.1. McCall's Quality Model (1977)

McCall, Richards, and Walters developed their quality model in 1977 for the United States Air Force.

It organizes eleven quality factors into three major perspectives:

|Perspective|Quality factors|Primary concern|
|---|---|---|
|Product Operation|Correctness, Reliability, Efficiency, Integrity, Usability|How well the software operates.|
|Product Revision|Maintainability, Flexibility, Testability|How easily the software can be modified and corrected.|
|Product Transition|Portability, Reusability, Interoperability|How effectively the software can be transferred or integrated into other environments.|

The model establishes relationships between high-level quality factors, more specific evaluation criteria, and measurable indicators.

Its historical importance lies in providing an organized way to connect user-oriented quality expectations with technical properties that developers could evaluate.

### 5.2. Boehm's Quality Model (1978)

Barry W. Boehm and his collaborators proposed a hierarchical quality model that organizes software characteristics according to general utility, operational usefulness, and maintainability.

Its top-level structure includes:

|High-level characteristic|Associated characteristics|
|---|---|
|General Utility|Overall usefulness of the software.|
|As-is Utility|Reliability, efficiency, and human engineering.|
|Maintainability|Testability, understandability, and modifiability.|
|Portability|Device independence and self-containedness.|

The model decomposes general quality objectives into progressively more specific characteristics and technical properties.

Unlike a simple checklist, its hierarchical structure attempts to establish relationships between what users expect from software and the technical properties that contribute to those expectations.

### 5.3. Evolution of Software Quality Models

The historical development of quality models can be summarized as follows:

```mermaid
timeline
    title Evolution of Software Quality Models
    1977 : McCall Quality Model
         : 11 quality factors
    1978 : Boehm Quality Model
         : Hierarchical quality structure
    1991 : ISO/IEC 9126
         : Standardized software quality model
    2011 : ISO/IEC 25010
         : 8 product quality characteristics
    2023 : ISO/IEC 25010
         : 9 product quality characteristics
         : Separate ISO/IEC 25019 quality-in-use model
```

A relevant historical clarification: ISO/IEC 25010:2011 is now withdrawn and superseded. Its familiar eight product characteristics included usability and portability. The 2023 revision introduced safety, replaced usability with interaction capability, and replaced portability with flexibility. Quality in use is now addressed separately by ISO/IEC 25019:2023.

[Official ISO/IEC 25010:2023 information](https://www.iso.org/standard/78176.html).

## 6. Software Quality Management

Software quality management comprises the activities and organizational practices used to establish, achieve, evaluate, and improve software quality.

Sommerville (2016), Chapter 24, pp. 701–723, identifies quality planning, standards, reviews, inspections, and software measurement as important elements of this process.

Three concepts must be distinguished.

### 6.1. Quality Assurance (QA)

Quality Assurance focuses on the processes, procedures, and standards intended to provide confidence that the required level of quality will be achieved.

Its orientation is primarily preventive and process-oriented.

Examples include establishing coding standards, defining review procedures, maintaining documented testing practices, conducting process audits, and ensuring that development teams follow agreed quality procedures.

### 6.2. Quality Control (QC)

Quality Control focuses on examining software products and deliverables to identify defects or non-conformities and determine whether they satisfy established quality requirements.

Its orientation is primarily product-oriented.

Examples include reviewing source code, executing test cases, inspecting requirements documents, analyzing static code checks, and evaluating release candidates.

### 6.3. Quality Improvement

Quality Improvement seeks to increase the organization's or development team's ability to produce software that satisfies quality requirements.

It involves analyzing defects, identifying recurring problems, modifying ineffective processes, and evaluating whether corrective actions improve results.

|Activity|Main question|
|---|---|
|Quality Assurance|Are appropriate processes being followed to achieve quality?|
|Quality Control|Does the resulting product satisfy the established requirements?|
|Quality Improvement|How can the process and product quality be improved?|

```mermaid
flowchart TD
    A["SOFTWARE QUALITY MANAGEMENT"]

    A --> B["Quality Assurance"]
    A --> C["Quality Control"]
    A --> D["Quality Improvement"]

    B --> B1["Standards and Procedures"]
    B --> B2["Process Audits"]
    B --> B3["Quality Planning"]

    C --> C1["Testing"]
    C --> C2["Reviews and Inspections"]
    C --> C3["Product Evaluation"]

    D --> D1["Defect Analysis"]
    D --> D2["Process Modification"]
    D --> D3["Continuous Improvement"]
```

Software testing is therefore an important quality control activity, but it is not synonymous with the entire quality management process.

**Source:** Sommerville (2016), Chapter 24, §24.1, pp. 701–705; §§24.3–24.4, pp. 710–716.

## 7. Software Quality Measurement

Software characteristics must be translated into observable evidence whenever possible. This is accomplished through software metrics.

A metric is a quantitative measure of a software product, development process, or associated documentation.

Metrics can be grouped into two principal categories:

**Product metrics:** Measure properties of the software itself, such as complexity, size, response time, or defect frequency.

**Process metrics:** Measure development activities, such as time required to resolve defects, development effort, or the number of defects discovered during code reviews.

Sommerville discusses these distinctions in Chapter 24, §24.5, pp. 717–723.

### 7.1. Examples of quality metrics

|Quality characteristic|Possible metric|Measurement|
|---|---|---|
|Performance efficiency|Response time|Milliseconds per request.|
|Reliability|Availability|Percentage of scheduled operating time.|
|Functional suitability|Functional test pass rate|Passed tests / Total tests × 100.|
|Security|Unresolved vulnerabilities|Number classified by severity.|
|Maintainability|Change implementation time|Average time required to implement a defined modification.|
|Compatibility|Successful interoperability tests|Successful interface tests / Total interface tests × 100.|
|Testability|Test coverage|Percentage of selected statements or branches executed by tests.|

### 7.2. Examples of quantitative evaluation
```
**Availability**

Availability can be calculated as:

[  
Availability = \frac{Uptime}{Total\ Scheduled\ Time}\times100  
]

For example, a system operating for 30 days has 43,200 scheduled minutes. If it experiences 30 minutes of downtime:

[  
Availability = \frac{43,170}{43,200}\times100  
]

[  
Availability \approx 99.93%  
]

**Test coverage**

[  
Coverage = \frac{Executed\ Statements}{Total\ Statements}\times100  
]

If automated tests execute 850 out of 1,000 statements:

[  
Coverage = 85%  
]
```


However, coverage does not demonstrate that all possible defects have been detected. A test can execute a statement without adequately verifying its behavior.

### 7.3. Limitations of software metrics

Not every quality characteristic can be measured directly.

For example, maintainability and understandability depend on several technical and human factors. Code complexity, modularity, and coupling can provide useful evidence, but none independently establishes the actual maintainability of a system.

Similarly, achieving 100% test coverage does not guarantee defect-free software.

Metrics must therefore be interpreted within their context rather than treated as absolute indicators of quality.

An additional distinction is important: internal attributes, such as cyclomatic complexity, can help predict external qualities, such as understandability or maintainability, but the relationship must be established and validated.

**Source:** Sommerville (2016), Chapter 24, §24.5, pp. 717–723.

## 8. Quality Trade-offs

Software quality characteristics can conflict because improving one property may introduce limitations in another.

Engineering decisions must therefore consider the priorities of the specific system.

|Trade-off|Explanation|
|---|---|
|Security vs. Performance|Additional encryption, authentication, and verification can introduce processing overhead.|
|Availability vs. Cost|Redundant infrastructure and backup systems improve availability but increase operational expenditure.|
|Flexibility vs. Complexity|Supporting numerous configurations and environments can increase architectural complexity.|
|Usability vs. Security|Additional authentication controls may introduce more interaction steps for users.|
|Maintainability vs. Short-term delivery|Rapid implementation without adequate structural consideration can increase future modification costs.|

Sommerville discusses these limitations in Chapter 24, §24.1, p. 705.

The objective is not to maximize every characteristic simultaneously. It is to establish appropriate quality priorities, specify measurable requirements, and justify engineering decisions according to the system's intended purpose.

## 9. Applied Example: Quality Specification for a University Management System

Consider a university management system responsible for student registration, academic records, course enrollment, and administrative operations.

The project team must translate general quality expectations into specific technical requirements.

The following table illustrates how the ISO/IEC 25010 model can be applied:

|Characteristic|Example quality requirement|
|---|---|
|Functional suitability|All approved enrollment operations must produce results consistent with the academic rules established by the university.|
|Performance efficiency|The 95th-percentile response time for course queries must not exceed 2 seconds under an agreed workload.|
|Compatibility|The system must exchange student and enrollment information with the university's financial platform through documented interfaces.|
|Interaction capability|All essential enrollment operations must be accessible through keyboard navigation and compatible with the specified screen-reader environment.|
|Reliability|Monthly service availability must be at least 99.9%, excluding agreed scheduled maintenance.|
|Security|Administrative operations must enforce role-based authorization, and all sensitive information must be protected during transmission.|
|Maintainability|Automated integration tests must cover the critical enrollment workflows, and software components must maintain documented interfaces.|
|Flexibility|The application must support an approved increase in concurrent enrollment workload without architectural replacement.|
|Safety|Where the system controls safety-relevant operational equipment, its software functions must prevent operation outside approved safety constraints.|

The numerical thresholds and technical conditions in this example are illustrative project decisions, not values imposed by ISO/IEC 25010.

The engineering team must establish suitable targets through stakeholder requirements, risk analysis, operational expectations, and available resources.

This example demonstrates how a quality model transforms abstract characteristics into concrete technical requirements that can be evaluated during development and operation.