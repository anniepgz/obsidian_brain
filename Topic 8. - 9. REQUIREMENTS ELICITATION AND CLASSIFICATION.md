**Requirements gathering techniques and functional, non-functional requirements, and constraints**

## 1. Requirements Elicitation and Gathering

### 1.1. Definition

Requirements elicitation is the process of discovering, collecting, and clarifying the needs and expectations of stakeholders regarding a proposed software system.

Its purpose is to obtain information about the application domain, existing workflows, expected functionality, operational conditions, and technical restrictions.

The information obtained is subsequently analyzed and transformed into documented requirements.

Elicitation is not simply asking customers what they want. Stakeholders may have incomplete knowledge of their actual needs, omit routine procedures they consider obvious, or describe solutions without fully understanding the underlying problem.

Consequently, requirements engineers must combine different information-gathering techniques.

**Source:** Sommerville (2016), Chapter 4, §4.3, pp. 112–119; ISO/IEC/IEEE 29148:2018, §3.1.20.

### 1.2. Requirements Elicitation Techniques

Four particularly important techniques are interviews, surveys, observation, and requirements workshops.

#### A. Interviews

Interviews involve direct communication between the requirements engineer and stakeholders to discover new requirements or clarify existing ones.

Two principal approaches are used:

|Type|Description|
|---|---|
|Open interviews|Questions are flexible, allowing the discussion to explore issues raised by stakeholders.|
|Closed interviews|A predefined set of questions guides the discussion and ensures that specific information is obtained.|

In practice, semi-structured interviews combine both approaches.

**Advantages:** They provide detailed information, allow clarification of ambiguous statements, and facilitate the investigation of stakeholder expectations.

**Limitations:** Results depend on the interviewer's preparation and ability to interpret responses. Stakeholders may omit implicit knowledge or misunderstand technical questions.

_Example:_ Interviewing university administrators to understand academic enrollment procedures, course restrictions, and student record management.

**Source:** Sommerville (2016), Chapter 4, §4.3.1.1, pp. 115–116; IREB (2025), _Requirements Elicitation Handbook_, §3.1.1.1.

#### B. Surveys and Questionnaires

Surveys collect information from multiple stakeholders through a structured set of questions, usually distributed electronically or on paper.

They are particularly useful when the requirements engineer needs information from a large population of users or wants to evaluate previously identified requirements.

Questionnaires can contain two types of questions:

|Type|Purpose|
|---|---|
|Closed-ended|Obtain standardized responses suitable for quantitative analysis.|
|Open-ended|Allow respondents to describe needs, problems, and suggestions in their own words.|

**Advantages:** They allow broad stakeholder participation, facilitate comparison of responses, and can produce statistical information.

**Limitations:** They provide less opportunity for immediate clarification. Poorly designed questions, low response rates, and unrepresentative samples can compromise the results.

_Example:_ Distributing a questionnaire to 2,000 university students to identify the most frequently encountered problems during course enrollment.

**Source:** IREB (2025), _Requirements Elicitation Handbook_, §3.1.1.2, pp. 71–74.

#### C. Observation

Observation consists of examining stakeholders performing their actual activities within their operational environment.

Unlike interviews, which depend on what people report about their work, observation allows the requirements engineer to identify how processes are actually performed.

An important form of observation is **ethnography**, in which the analyst studies the social and organizational environment surrounding a system's use.

**Advantages:** It reveals implicit requirements, undocumented procedures, workflow interruptions, and difficulties that stakeholders might not mention during interviews.

**Limitations:** It can be time-consuming and subject to observer bias. Observed activities should be interpreted carefully and confirmed through additional elicitation techniques.

_Example:_ Observing university administrative personnel processing enrollment requests to identify undocumented verification procedures and recurring workflow problems.

**Source:** Sommerville (2016), Chapter 4, §4.3.1.2, pp. 116–117; IREB (2025), §3.1.2, pp. 75–77.

#### D. Requirements Workshops

A requirements workshop is a structured and facilitated meeting in which selected stakeholders collaborate to define, discuss, and refine software requirements.

Its objective is to establish a shared understanding of the system and address differences between stakeholder expectations.

A typical workshop involves a facilitator, stakeholders, a recorder, and a workshop sponsor.

**Advantages:** It encourages collaboration, exposes conflicting requirements, and allows decisions to be discussed collectively.

**Limitations:** Its effectiveness depends on preparation, appropriate stakeholder participation, and effective facilitation. Differences in organizational authority can also influence the discussion.

_Example:_ Organizing a workshop involving university administrators, students, academic coordinators, and developers to agree on enrollment rules and system functionality.

**Source:** IREB (2025), _Requirements Elicitation Handbook_, §3.1.3.1, pp. 85–87.

### 1.3. Comparison of Elicitation Techniques

|Technique|Most suitable application|Main limitation|
|---|---|---|
|Interviews|Detailed investigation of individual stakeholder needs.|Dependence on communication and interpretation.|
|Surveys|Gathering information from large stakeholder populations.|Limited clarification and possible response bias.|
|Observation|Discovering actual workflows and implicit requirements.|Time consumption and observer bias.|
|Workshops|Reconciling expectations and establishing shared requirements.|Coordination and facilitation complexity.|

These techniques should not be considered mutually exclusive. Combining them generally provides a more complete understanding of the application domain.

```
flowchart TD
    A["Stakeholders and Existing Information"]
    A --> B["Interviews"]
    A --> C["Surveys"]
    A --> D["Observation"]
    A --> E["Requirements Workshops"]

    B --> F["Collected Information"]
    C --> F
    D --> F
    E --> F

    F --> G["Requirements Analysis"]
    G --> H["Documented Requirements"]
```

## 2. Classification of Requirements

Once requirements have been identified, they must be organized according to their purpose and the conditions they establish.

A fundamental classification distinguishes functional requirements, non-functional requirements, and constraints.

An important terminology clarification: Sommerville formally distinguishes functional and non-functional requirements, treating many implementation and organizational constraints as forms of non-functional requirements. For this study, constraints are also examined separately to make their role easier to identify.

### 2.1. Functional Requirements

Functional requirements describe the services a system must provide, its expected responses to inputs, and its behavior under specified conditions.

They define **what the system must do**.

Their specification should identify relevant inputs, processing activities, outputs, and exceptional situations.

Examples for a university enrollment system:

|ID|Requirement|
|---|---|
|FR-01|The system shall allow students to authenticate using their institutional credentials.|
|FR-02|The system shall display the courses available for enrollment.|
|FR-03|The system shall verify course prerequisites before confirming enrollment.|
|FR-04|The system shall prevent enrollment when the course has reached its maximum capacity.|
|FR-05|The system shall generate academic enrollment reports for authorized administrators.|

Functional requirements must be sufficiently precise to establish expected system behavior and support subsequent verification.

### 2.2. Non-Functional Requirements

Non-functional requirements describe quality attributes and operational conditions that constrain or characterize the services provided by the system.

They define **how the system must operate and what properties it must satisfy**.

Unlike functional requirements, which can frequently be associated with individual features, non-functional requirements often affect the system as a whole and may influence architectural decisions.

Sommerville (2016, §4.1.2, pp. 107–110) classifies non-functional requirements into three broad groups:

|Category|Description|Examples|
|---|---|---|
|Product requirements|Specify characteristics of the software and its runtime behavior.|Performance, reliability, security, usability.|
|Organizational requirements|Derive from policies and procedures established by the customer or development organization.|Required programming language, development standards, operational procedures.|
|External requirements|Originate from factors outside the organization or system.|Legislation, regulatory standards, ethical requirements.|

Examples of measurable non-functional requirements:

|ID|Requirement|
|---|---|
|NFR-01|The system shall respond to 95% of enrollment requests within two seconds under the specified normal workload.|
|NFR-02|The application shall maintain at least 99.9% monthly availability, excluding scheduled maintenance.|
|NFR-03|All sensitive information shall be encrypted during network transmission.|
|NFR-04|The system shall support 5,000 concurrent users under the specified performance test conditions.|

Whenever possible, non-functional requirements should be expressed quantitatively so that compliance can be objectively evaluated.

A statement such as "the application must be fast" is insufficient because it does not establish a measurable acceptance condition.

**Source:** Sommerville (2016), Chapter 4, §4.1.2, pp. 107–110, particularly Figures 4.3–4.5.

### 2.3. Constraints

Constraints establish restrictions that limit the possible implementation, operation, or development of a software system.

They define **the conditions and boundaries within which the engineering solution must be produced**.

Unlike functional requirements, constraints do not necessarily describe a service provided to users. Instead, they restrict the available technical or organizational alternatives.

Common types include:

|Constraint type|Description|Example|
|---|---|---|
|Technical|Restricts technologies, platforms, or infrastructure.|The application must use PostgreSQL as its database management system.|
|Organizational|Derives from institutional policies or development procedures.|Development must follow the organization's established coding standards.|
|Legal and regulatory|Establishes obligations imposed by applicable legislation or regulations.|Personal information must be processed according to applicable data protection legislation.|
|Environmental|Limits the hardware or operational environment.|The application must operate within the institution's existing server infrastructure.|
|Resource-related|Restricts available development resources.|The first release must be completed within the approved budget and schedule.|

Constraints must be identified early because they can substantially influence architectural design, technology selection, implementation decisions, and project feasibility.

**Source:** ISO/IEC/IEEE 29148:2018, §3.1.19, defines a requirement as a statement expressing a need together with its associated constraints and conditions. Sommerville (2016), §4.1.2, pp. 107–109, discusses implementation, organizational, and external constraints within non-functional requirements.

### 2.4. Comparative Classification

|Aspect|Functional requirements|Non-functional requirements|Constraints|
|---|---|---|---|
|Primary concern|System behavior and services.|Quality attributes and operational properties.|Restrictions on the solution or development process.|
|Main question|What must the system do?|How well or under what conditions must it operate?|What conditions must development respect?|
|Typical examples|Authentication, registration, report generation.|Performance, reliability, security.|Technology restrictions, legislation, budget.|
|Verification|Functional tests and behavioral validation.|Performance, security, reliability, and quality evaluations.|Compliance checks and inspection of development or technical decisions.|

The categories can overlap. For instance, a security requirement may establish a non-functional objective, while also generating functional requirements for authentication, authorization, and access control.

## 3. Integrated Example: Requirements Identification and Classification

Consider the development of a university enrollment system.

During interviews, the academic administration department explains that students must be prevented from enrolling in courses for which they have not completed the required prerequisites.

Observation reveals that administrators also verify available course capacity before confirming enrollment.

A survey indicates that students frequently encounter delays when consulting available courses. A requirements workshop establishes the expected enrollment procedures and confirms that the institution requires PostgreSQL as its database platform.

The collected information can then be translated into the following requirements:

|Identified need or condition|Classification|
|---|---|
|Students must be able to consult available courses.|Functional|
|The system must verify course prerequisites.|Functional|
|Enrollment requests must be processed within two seconds for 95% of requests under the specified workload.|Non-functional|
|Student information must be protected against unauthorized access.|Non-functional|
|The database platform must be PostgreSQL.|Constraint|
|Development must comply with institutional security policies.|Constraint|

This example illustrates the distinction between discovering stakeholder needs and formally classifying the resulting requirements. The elicitation technique identifies the information; requirements analysis determines how that information should be represented in the specification.