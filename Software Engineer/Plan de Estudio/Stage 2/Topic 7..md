# STAGE 2 — REQUIREMENTS ENGINEERING AND SYSTEMS ANALYSIS

# TOPIC 7. INTRODUCTION TO REQUIREMENTS ENGINEERING

## 1. Definition and Purpose

Requirements Engineering (RE) is the discipline concerned with discovering, analyzing, documenting, validating, and managing the requirements of a software system.

According to Ian Sommerville (2016), requirements describe the services that a system must provide and the constraints governing its operation and implementation.

Requirements Engineering establishes the connection between stakeholder expectations and the technical work performed by software engineers. Its purpose is to ensure that the system being developed addresses the actual problem rather than merely implementing an initially assumed solution.

The fundamental objectives are:

- Understand stakeholder needs and the application domain.
    
- Establish the functionality and constraints of the proposed system.
    
- Resolve ambiguities and inconsistencies in stakeholder expectations.
    
- Produce an agreed specification that guides development.
    
- Control requirement changes throughout the software lifecycle.
    

**Source:** Sommerville (2016), _Software Engineering_, 10th Edition, Chapter 4, p. 102.

## 2. Requirements and Stakeholders

A **stakeholder** is an individual, group, or organization that has an interest in, or is affected by, the resulting software system.

Stakeholders may include customers, end-users, administrators, developers, system operators, organizational managers, and regulatory authorities.

Their perspectives are not necessarily identical. A customer may prioritize business objectives, end-users may emphasize operational functionality, and developers may identify technical restrictions that affect implementation.

Requirements Engineering must reconcile these perspectives into a coherent description of the system.

Two fundamental levels of requirements are distinguished:

**User requirements:** High-level statements describing the services expected by users and the constraints under which the system must operate. They should be understandable to customers and other non-technical stakeholders.

**System requirements:** Detailed descriptions of the system's functions, operational behavior, and constraints. They provide a more precise technical basis for implementation and verification.

This distinction is important because requirements must communicate effectively with both stakeholders and development teams.

**Source:** Sommerville (2016), Chapter 4, §4.1, pp. 102–105.

## 3. Requirements Engineering Process

Requirements Engineering involves several interconnected activities. Sommerville identifies three principal activities in the requirements process, supported by requirements management.

|Activity|Purpose|
|---|---|
|Elicitation and analysis|Discover stakeholder needs, investigate the application domain, and examine requirements.|
|Specification|Document the requirements in a structured and understandable form.|
|Validation|Check whether the documented requirements accurately represent the system stakeholders need.|
|Requirements management|Control modifications, maintain consistency, and track requirements throughout development.|

The process can be represented as follows:

```
flowchart TD
    A["Requirements Elicitation and Analysis"]
    B["Requirements Specification"]
    C["Requirements Validation"]
    D["Approved Requirements Documentation"]
    E["Requirements Management"]

    A --> B --> C --> D
    C -.->|"Problems identified"| A
    E -.->|"Change control and traceability"| A
    E -.-> B
    E -.-> C
    D -.->|"New requirements or changes"| E
```

These activities should not be understood as strictly sequential phases. Requirements Engineering is inherently iterative: information discovered during analysis may modify previously documented requirements, while validation may reveal inconsistencies that require further investigation.

**Source:** Sommerville (2016), Chapter 4, §4.2, pp. 111–112; ISO/IEC/IEEE 29148:2018.

## 4. Why Requirements Engineering Is Necessary

Identifying software requirements is considerably more complex than simply asking users what features they want.

Several conditions make the process difficult:

**Stakeholder uncertainty:** Users may understand their problems but lack the technical knowledge or precision required to express the desired system behavior.

**Conflicting expectations:** Different stakeholders may have incompatible objectives, priorities, or interpretations of the same functionality.

**Incomplete information:** Important operational rules, exceptional situations, and organizational constraints may remain undiscovered during initial discussions.

**Changing requirements:** Organizational procedures, technologies, regulations, and stakeholder expectations can evolve during development.

**Communication problems:** Stakeholders and developers frequently use different terminology, which can produce misunderstandings when translating business needs into technical specifications.

Failure to address these problems can result in incorrect implementations, unnecessary development costs, architectural modifications, and software that does not satisfy its intended purpose.

**Source:** Sommerville (2016), Chapter 4, §4.3, pp. 112–115.

## 5. Practical Context: University Enrollment System

Consider a university commissioning a software application to manage student enrollment.

The institution initially requests a system that allows students to register for courses online.

However, this statement alone is insufficient to guide development. Requirements engineers must investigate the actual academic procedures.

They need to establish questions such as:

- Which students are authorized to enroll?
    
- What prerequisites must be satisfied?
    
- How are course capacity limits enforced?
    
- How are timetable conflicts handled?
    
- Which academic personnel can modify enrollment records?
    
- During which periods is registration permitted?
    

The answers establish the actual requirements that developers must understand before designing the system.

This illustrates the central purpose of Requirements Engineering: transforming an initial problem description into an agreed and sufficiently precise understanding of the software that must be developed.

## 6. Reference Material

**Principal textbook**

Sommerville, I. (2016). _Software Engineering_ (10th ed.). Pearson.

- Chapter 4 — Requirements Engineering, pp. 102–134.
    
- §4.1 — Functional and Non-functional Requirements, pp. 105–110.
    
- §4.2 — Requirements Engineering Processes, pp. 111–112.
    
- §4.3 — Requirements Elicitation, pp. 112–119.
    

[Publisher's official book page](https://www.pearson.com/en-us/subject-catalog/p/software-engineering/P200000003258/9780133943030)

**Professional standard**

ISO/IEC/IEEE 29148:2018 — _Systems and Software Engineering: Life Cycle Processes — Requirements Engineering._

Establishes requirements engineering processes, requirement characteristics, and the information products associated with requirements development and management.

[Official ISO standard page](https://www.iso.org/standard/72089.html)