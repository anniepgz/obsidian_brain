---
tags:
  - waterfall
  - incremental
  - iterative
  - spiral
  - scrum
  - kanban
---
## 1. Development Models and Methodologies

A software development process defines the technical, organizational, and managerial activities involved in producing a software system. However, the order in which these activities are performed can vary considerably between projects.

A **software process model** establishes a conceptual structure for organizing development activities. A **development methodology** establishes a more detailed approach involving practices, procedures, techniques, and guidelines for carrying out development.

These concepts should not be confused with development frameworks. A framework, such as Scrum, provides a defined structure within which teams organize their work while retaining flexibility in the techniques they use.

The principal approaches studied in this topic are:

|Approach|Classification|Main characteristic|
|---|---|---|
|Waterfall|Sequential process model|Development organized into successive phases.|
|Incremental|Development model|Software functionality delivered in successive increments.|
|Iterative|Development approach|Repeated development cycles refine the solution.|
|Spiral|Risk-driven process model|Repeated cycles organized around risk identification and resolution.|
|Agile|Development philosophy and family of methods|Adaptation, collaboration, and incremental delivery.|
|Scrum|Agile framework|Work organized into fixed-length Sprints.|
|Kanban|Flow-management strategy|Work managed through visualization and controlled workflow.|

An important distinction is that these approaches are not necessarily mutually exclusive. A software project can combine incremental delivery, iterative refinement, Agile practices, and formal architectural planning.

**Source:** Sommerville (2016), _Software Engineering_, 10th Edition, Chapter 2, §2.1, pp. 45–53; Chapter 3, §3.1, pp. 75–77.

## 2. Waterfall Model

### 2.1. Definition

The Waterfall Model is a plan-driven software development model in which development activities are organized into successive phases. Each phase produces defined outputs that serve as inputs for subsequent activities.

The model is associated with the work of Winston W. Royce (1970), which describes a staged approach to developing large software systems.

Its classical representation divides development into five principal phases:

1. Requirements analysis and definition.
2. System and software design.
3. Implementation and unit testing.
4. Integration and system testing.
5. Operation and maintenance.

### 2.2. Process structure

```mermaid
flowchart TB
    A["Requirements Analysis and Definition"]
    B["System and Software Design"]
    C["Implementation and Unit Testing"]
    D["Integration and System Testing"]
    E["Operation and Maintenance"]
    A --> B
    B --> C
    C --> D
    D --> E
    B -.->|"Requirements feedback"| A
    C -.->|"Design corrections"| B
    D -.->|"Implementation corrections"| C
    E -.->|"Maintenance changes"| D
    %% mermaid-flow:pos A=345,-325 B=345,-231 C=345,-137 D=345,-43 E=345,51
```

The model emphasizes phase completion, documentation, and formal transition between development activities. Although its traditional representation appears sequential, feedback and corrective actions can return work to previous phases.

### 2.3. Characteristics

The Waterfall Model relies on relatively extensive initial planning and requirements specification. Its effectiveness therefore depends on the ability to establish sufficiently stable requirements and control changes during development.

Its principal advantages are straightforward project organization, clearly identifiable deliverables, defined responsibilities, and extensive documentation. These characteristics can be valuable when several organizations participate in a project or when regulatory requirements demand formal verification records.

Its main limitation is the cost of accommodating significant changes after earlier phases have been completed. Incorrect or incomplete requirements may remain undetected until implementation or system testing, resulting in substantial rework.

### 2.4. Appropriate applications

Sommerville identifies embedded systems, critical systems requiring extensive safety or security analysis, and large systems developed by several partner organizations as situations in which plan-driven approaches can be appropriate.

The model is less suitable when requirements change rapidly and continuous customer feedback is essential.

### 2.5 Problemas frecuentes de waterfall

1. Es raro que los proyectos reales sigan el flujo secuencial propuesto por el modelo. Aun que el modelo lineal acepta repeticiones, lo hace en forma indirecta. Como resultado, los cambios generan confusión conforme el equipo del proyecto avanza.
2. A menudo, es difícil para el cliente enunciar en forma explícita todos los requerimien tos. El modelo de la cascada necesita que se haga y tiene dificultades para aceptar la in certidumbre natural que existe al principio de muchos proyectos. 
3. El cliente debe tener paciencia. No se dispondrá de una versión funcional del(de los) programa(s) hasta que el proyecto esté muy avanzado. Un error grande sería desastroso si se detectara hasta revisar el programa en funcionamiento

## 3. Incremental Development Model

### 3.1. Definition

Incremental development is an approach in which software is constructed and delivered through successive versions, with each version incorporating additional functionality.

Instead of waiting until the complete system is finished, the development team prioritizes functionality and produces usable portions of the product progressively.

Each increment undergoes specification, development, and validation before being integrated into the evolving system.

### 3.2. Process structure

```mermaid
flowchart TD
    A["Initial Requirements and Architecture"]
    B["Increment 1: Core Functionality"]
    C["Increment 2: Additional Functionality"]
    D["Increment 3: Extended Functionality"]
    E["Final Integrated Product"]

    A --> B --> C --> D --> E

    B -.->|"User feedback"| A
    C -.->|"User feedback"| B
    D -.->|"User feedback"| C
```

### 3.3. Characteristics

The development team identifies the most important functionality and assigns it to successive increments. Earlier increments generally prioritize essential features, while later versions expand the system's capabilities.

The customer can evaluate the product earlier than in a traditional Waterfall project, allowing requirements and priorities to be adjusted during development.

The principal advantages are earlier delivery of useful functionality, reduced cost of implementing requirements changes, and more frequent opportunities for customer feedback.

However, incremental development requires careful architectural planning. Poorly defined interfaces or incompatible components can create integration problems as additional functionality is introduced.

A distinction must also be established between incremental development and incremental delivery. A development increment can be produced and evaluated without necessarily being released into the customer's operational environment.

**Source:** Sommerville (2016), Chapter 2, §2.1.2, pp. 50–51; §2.3.2, pp. 63–64.

## 4. Iterative Development Model

### 4.1. Definition

Iterative development is an approach in which the software solution is progressively refined through repeated development cycles.

Each iteration revisits relevant activities such as requirements analysis, design, implementation, and testing. The results are evaluated, and the information obtained is used to improve subsequent versions.

Unlike a strictly sequential process, iteration recognizes that requirements and technical understanding can evolve during development.

### 4.2. Iterative versus Incremental Development

These concepts are closely related, but they describe different aspects of development.

|Iterative development|Incremental development|
|---|---|
|Focuses on refining and improving an existing solution through repeated cycles.|Focuses on adding functionality through successive portions of the product.|
|Repeated evaluation leads to modifications in the solution.|Each increment increases the system's functional capabilities.|
|Emphasizes learning and refinement.|Emphasizes progressive construction and delivery.|

Consider the development of an authentication module.

An iterative approach might begin with basic authentication, then refine password validation, session handling, and security mechanisms through successive versions.

An incremental approach might initially implement authentication, then add password recovery, multi-factor authentication, and account-management functionality as separate increments.

In professional development, both approaches are frequently combined: each increment introduces additional functionality, while iterative cycles refine its implementation.

### 4.3. Process representation

```mermaid
flowchart TD
    A["Initial Requirements"]
    B["Iteration 1"]
    C["Evaluation and Feedback"]
    D["Iteration 2: Refinement"]
    E["Evaluation and Feedback"]
    F["Iteration 3: Further Refinement"]
    G["Completed Solution"]

    A --> B --> C --> D --> E --> F --> G

    C -.->|"Modify understanding"| B
    E -.->|"Modify design and implementation"| D
```

An important application of iterative development is prototyping. A prototype is an early version of a system used to investigate requirements, evaluate design alternatives, or obtain stakeholder feedback before committing to a final implementation.

### 4.4. Prototipos

Es frecuente que un cliente defina un conjunto de objetivos generales para el software, pero que no identifique los requerimientos detallados para las funciones y características. En otros casos, el desarrollador tal vez no esté seguro de la eficiencia de un algoritmo, de la adaptabilidad de un sistema operativo o de la forma que debe adoptar la interacción entre el humano y la máquina. En estas situaciones, y muchas otras, el paradigma de hacer prototipos tal vez ofrezca el mejor enfoque. El ideal es que el prototipo sirva como mecanismo para identificar los requerimientos del software.

No obstante, hacer prototipos llega a ser problemático por las siguientes razones:
1. Los participantes ven lo que parece ser una versión funcional del software, sin darse cuenta de que el prototipo se obtuvo de manera caprichosa; no perciben que en la prisa por hacer que funcionara, usted no consideró la calidad general del software o la facilidad de darle mantenimiento a largo plazo. Cuando se les informa que el producto debe rehacerse a fin de obtener altos niveles de calidad, los participantes gritan que es usted un tonto y piden “unos cuantos arreglos” para hacer del prototipo un producto funcio nal. Con demasiada frecuencia, el gerente de desarrollo del software cede. 
2. Como ingeniero de software, es frecuente que llegue a compromisos respecto de la implementación a fin de hacer que el prototipo funcione rápido. Quizá utilice un sistema operativo inapropiado, o un lenguaje de programación tan sólo porque cuenta con él y lo conoce; tal vez implementó un algoritmo ineficiente sólo para demostrar capacidad. Después de un tiempo, quizá se sienta cómodo con esas elecciones y olvide todas las razones por las que eran inadecuadas. La elección de algo menos que lo ideal ahora ha pasado a formar parte del sistema.
## 5. Spiral Model

### 5.1. Definition

The Spiral Model, proposed by Barry W. Boehm in 1988, is a risk-driven software development model that combines iterative development, prototyping, evaluation, and systematic risk management.

Its defining characteristic is that each development cycle is organized around identifying and addressing risks before committing substantial resources to subsequent activities.

Unlike Waterfall, which emphasizes the sequence of development phases, Spiral emphasizes evaluating alternatives and controlling uncertainty throughout the project.

### 5.2. Four principal activities

Each spiral cycle consists of four principal activities:

**1. Determine objectives, alternatives, and constraints.**

Establish the objectives of the current development cycle, identify possible technical solutions, and define relevant constraints involving cost, schedule, performance, and interfaces.

**2. Evaluate alternatives and identify and resolve risks.**

Analyze the available alternatives and identify uncertainties that could threaten the project. Depending on the identified risks, the team may develop prototypes, simulations, benchmarks, or conduct additional technical investigations.

**3. Develop and verify the next-level product.**

Implement the selected solution and verify that the resulting product or prototype satisfies the objectives established for the current cycle.

**4. Plan the next phase.**

Review the results, evaluate remaining risks, and establish the objectives and resources required for the subsequent cycle.

### 5.3. Process representation

```mermaid
flowchart TD
    A["1. Determine Objectives, Alternatives and Constraints"]
    B["2. Evaluate Alternatives and Resolve Risks"]
    C["3. Develop and Verify Next-Level Product"]
    D["4. Plan Next Phase"]
    E{"Continue Development?"}
    F["Next Spiral Cycle"]
    G["Release or Terminate Project"]

    A --> B --> C --> D --> E
    E -->|"Yes"| F
    F --> A
    E -->|"No"| G
```

### 5.4. Characteristics and applications

The Spiral Model is particularly appropriate for large, complex, and high-risk projects in which technical uncertainties must be investigated before full implementation.

Its major advantage is the explicit integration of risk analysis into every development cycle. It also allows different development approaches, including prototyping and more formal methods, to be incorporated according to project requirements.

Its limitations include the complexity of risk assessment, the need for experienced engineering personnel, and the management effort required to coordinate successive cycles.

For this reason, its application is most justified when the risks involved warrant this additional control.

**Original reference:** Boehm, B. W. (1988). _A Spiral Model of Software Development and Enhancement_. IEEE Computer, 21(5), pp. 61–72. DOI: 10.1109/2.59.

[Access the original research paper](https://www.cs.kent.edu/~jmaletic/cs63902/Papers/boehm1988.pdf).

## 6. Agile Development

### 6.1. Definition

Agile development is an approach to software engineering that emphasizes adaptability, continuous feedback, collaboration, and the incremental delivery of working software.

It emerged in response to the limitations of heavily plan-driven development approaches, particularly in projects where requirements and stakeholder expectations change frequently.

A significant milestone was the publication of the **Manifesto for Agile Software Development** in February 2001, authored by seventeen software development practitioners.

The manifesto established four fundamental values:

| Traditional emphasis        | Agile preference             |
| --------------------------- | ---------------------------- |
| Processes and tools         | Individuals and interactions |
| Comprehensive documentation | Working software             |
| Contract negotiation        | Customer collaboration       |
| Following a plan            | Responding to change         |

The values on the right remain important; Agile gives greater priority to the elements on the left.

### 6.2. Fundamental principles

The Agile Manifesto is supported by twelve principles. Some of its most significant ideas are:

- Early and continuous delivery of valuable software.
- Acceptance of changing requirements, including during late development.
- Frequent delivery of functional software.
- Continuous collaboration between developers and business stakeholders.
- Sustainable development pace.
- Continuous attention to technical excellence and good design.
- Preference for simplicity and minimizing unnecessary work.
- Regular evaluation of team effectiveness and adaptation of working practices.

These principles establish the reasoning behind Agile development methods. They are not a mandatory sequence of development phases.

### 6.3. Agile development process

Agile approaches organize requirements, design, implementation, and testing into recurring development cycles.

```mermaid
flowchart TD
    A["Product Requirements"]
    B["Prioritize Work"]
    C["Development Iteration"]
    D["Working Software Increment"]
    E["Customer and Stakeholder Feedback"]
    F{"Requirements or Priorities Change?"}

    A --> B --> C --> D --> E --> F
    F -->|"Yes"| A
    F -->|"No"| B
```

An important characteristic of Agile is that feedback can influence both the next development iteration and the current understanding of requirements.

Agile should not be interpreted as the elimination of planning, documentation, design, or engineering standards. These remain necessary, but their level of detail and timing are adapted to the project's needs.

### 6.4. Advantages and limitations

Agile facilitates adaptation to changing requirements, early evaluation of functionality, and direct stakeholder involvement. It also encourages continuous improvement and close collaboration between development team members.

However, it depends on effective communication, stakeholder availability, disciplined technical practices, and an appropriate level of team autonomy.

Large projects, contractual restrictions, regulatory requirements, and distributed development environments can introduce additional coordination difficulties.

**Source:** Sommerville (2016), Chapter 3, §3.1, pp. 75–77; §3.4.1, pp. 89–91; Agile Manifesto (2001), Four Values and Twelve Principles.

## 7. Scrum Framework

### 7.1. Definition

Scrum is a lightweight Agile framework designed to help teams develop valuable products through iterative and incremental work.

According to the official _Scrum Guide_ (Schwaber and Sutherland, 2020), Scrum is founded on empiricism and Lean thinking.

Empiricism establishes that knowledge is obtained through experience and observation. Lean thinking emphasizes reducing waste and focusing on essential activities.

Scrum organizes work into fixed-length iterations called **Sprints**, during which the team produces a potentially releasable product Increment.

The framework is based on three empirical pillars:

|Pillar|Meaning|
|---|---|
|Transparency|Relevant work and its progress must be visible and understandable.|
|Inspection|Work products and progress are examined regularly.|
|Adaptation|Processes and plans are adjusted when inspection reveals deviations or new information.|

### 7.2. Scrum accountabilities

The Scrum Team consists of three specific accountabilities.

|Accountability|Responsibility|
|---|---|
|Product Owner|Maximizes product value and manages the Product Backlog.|
|Scrum Master|Establishes Scrum as defined in the guide and improves the team's effectiveness.|
|Developers|Create a usable product Increment during each Sprint.|

The Scrum Team is cross-functional and self-managing. It collectively possesses the necessary competencies to produce valuable product Increments.

The 2020 Scrum Guide uses the term _accountabilities_ rather than treating these as conventional project-management positions.

### 7.3. Scrum events

Scrum establishes five events, with the Sprint acting as the container for the other four.

| Event                | Purpose                                                                          | Duration                              |
| -------------------- | -------------------------------------------------------------------------------- | ------------------------------------- |
| Sprint               | Produces a valuable Increment within a fixed timeframe.                          | One month or less.                    |
| Sprint Planning      | Establishes the Sprint Goal and selects the work to be performed.                | Up to 8 hours for a one-month Sprint. |
| Daily Scrum          | Inspects progress toward the Sprint Goal and adapts the immediate work plan.     | 15 minutes.                           |
| Sprint Review        | Evaluates the Sprint outcome with stakeholders and considers future adaptations. | Up to 4 hours for a one-month Sprint. |
| Sprint Retrospective | Identifies improvements to the team's quality and effectiveness.                 | Up to 3 hours for a one-month Sprint. |

Shorter Sprints generally require shorter timeboxes for the corresponding events.

### 7.4. Scrum artifacts

Scrum defines three artifacts that provide transparency about work and product value.

|Artifact|Description|Commitment|
|---|---|---|
|Product Backlog|Ordered and evolving list of work required to improve the product.|Product Goal|
|Sprint Backlog|Sprint Goal, selected Product Backlog items, and the plan to deliver them.|Sprint Goal|
|Increment|Concrete, usable addition to the product that meets the Definition of Done.|Definition of Done|

The Definition of Done establishes the quality conditions that an Increment must satisfy before being considered complete.

### 7.5. Scrum process diagram

```mermaid
flowchart TD
    A["Product Owner maintains Product Backlog"]
    B["Sprint Planning"]
    C["Sprint Backlog"]
    D["Development During Sprint"]
    E["Daily Scrum"]
    F["Usable Product Increment"]
    G["Sprint Review"]
    H["Sprint Retrospective"]
    I["Updated Product Backlog"]

    A --> B --> C --> D
    D <--> E
    D --> F --> G --> H --> I
    I --> B
```

This diagram illustrates a simplified Scrum cycle. The Daily Scrum takes place throughout the Sprint, while the other events provide structured opportunities for planning, inspection, and adaptation.

The Sprint produces an Increment that must satisfy the Definition of Done; completing a Sprint does not automatically mean that the Increment must be released to users.

**Primary source:** Schwaber, K., & Sutherland, J. (2020). _The Scrum Guide_, pp. 3–12.

[Download the official Scrum Guide (PDF)](https://scrumguides.org/docs/scrumguide/v2020/2020-Scrum-Guide-US.pdf).

## 8. Kanban Method

### 8.1. Definition

Kanban is a strategy for optimizing the flow of value through a process. In software development, it provides a way to visualize, manage, and continuously improve the movement of work items through a defined workflow.

Unlike Scrum, Kanban does not require fixed-length iterations, predefined team accountabilities, or a prescribed sequence of events.

Its approach emphasizes controlling work in progress (WIP), improving workflow efficiency, and delivering value predictably.

The current _Kanban Guide_, Edition 2025.5, identifies three fundamental practices:

1. Defining and visualizing the workflow.
2. Actively managing work items within the workflow.
3. Continuously improving the workflow.

### 8.2. Kanban board

A Kanban board is a visual representation of the workflow. Work items move through columns representing the states established by the team.

A typical software development board may use the following structure:

```mermaid
flowchart LR
    A["Backlog"]
    B["Ready"]
    C["In Progress<br/>WIP Limit: 3"]
    D["Code Review"]
    E["Testing"]
    F["Done"]

    A --> B --> C --> D --> E --> F
```

The board makes the status of work visible and allows the team to identify bottlenecks and excessive accumulation of unfinished tasks.

The columns shown are illustrative rather than mandatory. Each team defines its own workflow according to the nature of its work.

### 8.3. Work in Progress (WIP)

Work in Progress refers to the number of work items that have started but have not yet been completed.

Kanban establishes explicit WIP controls to prevent teams from starting more tasks than they can effectively handle.

For example, suppose a development team establishes a WIP limit of three tasks in its implementation stage. Once three tasks are already being processed, the team should avoid introducing a fourth until capacity becomes available or an explicitly agreed exception applies.

This encourages a pull-based workflow: new work is selected when the team has the capacity to process it.

Controlling WIP helps reduce excessive task switching, exposes bottlenecks, and supports more predictable delivery.

### 8.4. Kanban flow metrics

The Kanban Guide (2025.5) establishes four mandatory flow metrics:

| Metric        | Definition                                                    |
| ------------- | ------------------------------------------------------------- |
| WIP           | Number of work items started but not completed.               |
| Throughput    | Number of work items completed per unit of time.              |
| Work Item Age | Time elapsed since a work item started and up to the present. |
| Cycle Time    | Time elapsed between the start and completion of a work item. |

These metrics provide information about workflow performance and help teams identify opportunities for improvement.

### 8.5. Characteristics and applications

Kanban is particularly useful when work arrives continuously and priorities may change during execution, such as software maintenance, technical support, bug resolution, and operational development teams.

Its flexibility allows organizations to introduce workflow visualization and WIP controls without replacing their entire existing development process.

It can also complement Scrum or other development approaches.

**Source:** Coleman, J., & Vacanti, D. (2025). _The Kanban Guide_, Edition 2025.5, sections "Definition of Kanban", "Kanban Practices", and "Flow Metrics".

[Read the official Kanban Guide](https://kanbanguides.org/the-kanban-guide/2025.5/).

## 9. Comparative Analysis of Development Approaches

The following table summarizes the essential differences between the approaches studied.

|Approach|Organization of work|Delivery structure|Main focus|
|---|---|---|---|
|Waterfall|Sequential phases|Typically final delivery|Planning and formal control.|
|Incremental|Successive development increments|Multiple versions|Progressive functionality.|
|Iterative|Repeated development cycles|Refined versions|Continuous refinement.|
|Spiral|Risk-driven development cycles|Successive product versions|Risk identification and resolution.|
|Agile|Adaptive and collaborative cycles|Frequent increments|Customer value and adaptability.|
|Scrum|Fixed-length Sprints|Increment per Sprint|Inspection and adaptation.|
|Kanban|Continuous workflow|Continuous flow|WIP control and workflow optimization.|

It is especially important to recognize that Agile, Scrum, and Kanban operate at different conceptual levels. Agile establishes values and principles, Scrum provides a defined framework for organizing iterative work, and Kanban provides a strategy for managing the flow of work.

## 10. Selecting an Appropriate Development Approach

The selection of a development approach depends on the characteristics and constraints of the project rather than on the popularity of a particular methodology.

| Project characteristics                                           | Possible approach                       |
| ----------------------------------------------------------------- | --------------------------------------- |
| Stable requirements and formal documentation requirements         | Waterfall or another plan-driven model. |
| Need to deliver functionality progressively                       | Incremental development.                |
| Requirements and design need continuous refinement                | Iterative development.                  |
| Significant technical uncertainty and high project risks          | Spiral Model.                           |
| Frequently changing requirements and continuous customer feedback | Agile approaches.                       |
| Product development organized around fixed-length delivery cycles | Scrum.                                  |
| Continuous incoming work and priority changes                     | Kanban.                                 |

Hybrid approaches are also common. For example, an organization may maintain a formally approved architecture and requirements baseline while using Scrum for development and Kanban for operational support.

The essential consideration is the relationship between the project's requirements, risks, team organization, and selected process.