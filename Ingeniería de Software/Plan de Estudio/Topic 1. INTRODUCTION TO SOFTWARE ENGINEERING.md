## 1. Definition of Software Engineering

Software Engineering is a discipline concerned with the systematic development, operation, and maintenance of software systems. Its purpose is to apply engineering principles, methods, and tools to the production of software that satisfies specified requirements while respecting constraints related to quality, cost, time, and available resources.

The classical definition established by IEEE Std 610.12-1990 describes Software Engineering as:

> The application of a systematic, disciplined, quantifiable approach to the development, operation, and maintenance of software; that is, the application of engineering to software.

This definition, reproduced in the IEEE Computer Society's SWEBOK Guide v4.0a (Introduction to the Guide, p. xxxvii), establishes three fundamental characteristics:

- **Systematic:** Development follows an organized process in which activities, dependencies, and expected results are identified. This provides a coherent structure for transforming requirements into an operational product.
- **Disciplined:** Engineering practices are applied consistently through established methods, standards, reviews, documentation, and configuration control. Technical decisions must be justified rather than based exclusively on individual preference.
- **Quantifiable:** Development and product characteristics are evaluated using measurable indicators. Examples include execution time, defect density, test coverage, availability, development effort, and maintenance cost.

The definition also identifies three major dimensions of the software lifecycle: development, operation, and maintenance. Software Engineering therefore extends beyond implementation and considers the complete existence of a software product.

### 1.1. What constitutes software?

Software should not be understood exclusively as source code. According to the terminology presented in SWEBOK and Sommerville, a software product encompasses programs and associated elements required for its operation and use.

These elements can include:

- Executable programs and source code.
- Configuration data.
- Software libraries and dependencies.
- Technical and user documentation.
- Procedures required for installation, operation, and maintenance.

The distinction is relevant because a professionally developed system must be usable and maintainable by people other than its original developers. Consequently, its engineering deliverables cannot be reduced to executable instructions.

**Reference:** Sommerville (2016), Chapter 1, §1.1, pp. 19–21; SWEBOK Guide v4.0a, Introduction, p. xxxvii.

### 1.2. Software Engineering versus programming

Programming is an activity involving the implementation of algorithms and computational logic through programming languages. Software Engineering incorporates programming but addresses a broader set of problems associated with producing and sustaining software.

|Programming|Software Engineering|
|---|---|
|Focuses primarily on implementing computational logic.|Addresses the complete production and evolution of software.|
|Emphasizes algorithms, data structures, and source code.|Includes requirements, architecture, implementation, verification, deployment, and maintenance.|
|Can be performed individually.|Professional projects commonly require coordinated teams and defined responsibilities.|
|A successful implementation may be sufficient for a personal program.|Requires consideration of quality, operational constraints, documentation, and future modifications.|

Software Engineering must also be distinguished from Computer Science. Computer Science investigates the theoretical foundations and principles of computation, whereas Software Engineering applies relevant scientific and technological knowledge to solve practical software production problems.

The two disciplines are complementary rather than interchangeable: Computer Science provides theoretical foundations, while Software Engineering incorporates those foundations into practical solutions under real-world constraints.

**Reference:** Sommerville (2016), Chapter 1, §1.1.1, pp. 21–23; SWEBOK Guide v4.0a, Introduction, pp. xxxvii–xxxviii.

## 2. Objectives of Software Engineering

The fundamental objective of Software Engineering is to produce software systems that satisfy stakeholder requirements and achieve the required quality within defined technical, economic, and temporal constraints.

This objective can be understood through the following engineering considerations.

### 2.1. Requirements satisfaction

A software system must implement the functionality established by its requirements and operate according to the conditions specified for its intended environment. This requires correctly identifying stakeholder needs and translating them into verifiable technical specifications.

Requirements satisfaction is not equivalent to implementing a collection of requested features. The resulting system must also behave correctly under the conditions in which it is expected to operate.

### 2.2. Software quality

Software quality encompasses both functional behavior and non-functional properties. Sommerville identifies four essential product characteristics:

|Attribute|Engineering significance|
|---|---|
|Acceptability|The product must be understandable, usable, and compatible with the intended users' environment.|
|Dependability and security|The system must provide the required reliability, safety, and protection against unauthorized access or damage.|
|Efficiency|Computational resources must be used appropriately, considering response time, processing time, and resource utilization.|
|Maintainability|The system must permit modifications to accommodate corrections and changing requirements.|

These characteristics must influence engineering decisions throughout development. Their relative importance depends on the system's application domain.

For example, safety and dependability are particularly significant in medical control systems, whereas responsiveness and interaction quality are major considerations in interactive applications.

### 2.3. Economic and temporal control

Software development takes place under constraints involving budget, personnel, infrastructure, and delivery deadlines. Software Engineering provides methods for estimating effort, allocating resources, evaluating alternatives, and controlling project execution.

The objective is not simply to minimize initial development expenditure. Engineering decisions must account for the total cost of producing, operating, and maintaining the system.

A design that reduces initial implementation effort but introduces substantial maintenance difficulties may be economically inefficient over the product's lifetime.

### 2.4. Manageability and maintainability

As software systems grow, their internal components and dependencies become increasingly difficult to understand and modify. Software Engineering employs modularity, abstraction, architecture, and controlled development practices to manage this complexity.

Maintainability is particularly important because software requirements and operational environments change. A product must therefore be capable of evolving without requiring uncontrolled modifications to its entire implementation.

### 2.5. Reliability and risk reduction

Engineering practices must identify and reduce risks associated with defects, failures, security vulnerabilities, and incorrect system behavior.

Verification, validation, technical reviews, testing, and risk analysis provide mechanisms for evaluating whether the software is suitable for its intended application.

This consideration becomes especially important in safety-critical systems, where software failures can have significant consequences.

**Reference:** Sommerville (2016), Chapter 1, §1.1.1, pp. 21–23; SWEBOK Guide v4.0a, Introduction, pp. xxxvii–xxxix.

## 3. Scope of Software Engineering

The scope of Software Engineering includes the technical and organizational activities required to specify, construct, verify, operate, and evolve software products.

Sommerville identifies four fundamental activities common to software processes:

1. **Software specification:** Establishing the system's functionality and operational constraints through collaboration between customers and engineers.
    
2. **Software development:** Designing and implementing the specified system.
    
3. **Software validation:** Evaluating whether the resulting software satisfies customer requirements.
    
4. **Software evolution:** Modifying the product to accommodate changing requirements and operational conditions.
    

These activities provide a general conceptual framework. They do not necessarily occur as strictly sequential phases; depending on the development process, they may overlap or be repeated.

```
flowchart TD
    A["Software Specification"] --> B["Software Development"]
    B --> C["Software Validation"]
    C --> D["Operation and Use"]
    D --> E["Software Evolution"]
    E --> A
```

### 3.1. Software Engineering Body of Knowledge

For a more comprehensive classification, the IEEE Computer Society maintains the **Guide to the Software Engineering Body of Knowledge (SWEBOK)**.

Version 4.0a, released in September 2025, organizes the recognized discipline into 18 Knowledge Areas (KAs):

|No.|Knowledge Area|
|---|---|
|1|Software Requirements|
|2|Software Architecture|
|3|Software Design|
|4|Software Construction|
|5|Software Testing|
|6|Software Engineering Operations|
|7|Software Maintenance|
|8|Software Configuration Management|
|9|Software Engineering Management|
|10|Software Engineering Process|
|11|Software Engineering Models and Methods|
|12|Software Quality|
|13|Software Security|
|14|Software Engineering Professional Practice|
|15|Software Engineering Economics|
|16|Computing Foundations|
|17|Mathematical Foundations|
|18|Engineering Foundations|

The first 15 areas characterize the principal professional knowledge areas of Software Engineering, while the remaining three provide supporting foundations.

This classification demonstrates that the discipline extends beyond programming and includes technical design, economic evaluation, professional practice, operational management, and the scientific foundations required to engineer software systems.

**Reference:** SWEBOK Guide v4.0a, Introduction to the Guide, pp. xxxvii–xl, particularly Table I.1, p. xxxix.

## 4. Evolution of Software Engineering

The historical development of Software Engineering is closely connected to the increasing complexity of computing systems and the need for more reliable software production practices.

### 4.1. Origins and the software crisis

During the early development of computing, software was generally produced for comparatively specialized systems. As computational capabilities increased, organizations began requiring larger applications with more complex functionality and extensive interactions.

The development practices available at the time were insufficient to manage some of these increasingly ambitious projects.

The resulting difficulties became associated with the term **software crisis**, referring to problems such as:

- Failure to meet specified requirements.
    
- Unreliable system behavior.
    
- Development costs exceeding estimates.
    
- Delayed delivery.
    
- Difficulties estimating and controlling progress.
    
- Increasing maintenance complexity.
    

An important historical event was the NATO Software Engineering Conference, held in Garmisch, Germany, from October 7 to 11, 1968.

The expression _Software Engineering_ was deliberately selected by the conference organizers to emphasize the need for software production to be based on theoretical foundations and practical disciplines comparable to those established in traditional engineering fields.

The conference discussions addressed software design, production, distribution, and service. Its report, edited by Peter Naur and Brian Randell, was published in January 1969.

The report also documented disagreements among participants about the extent of the software crisis. Nevertheless, there was considerable concern about the gap between the complexity of software systems being demanded and the methods available to produce them reliably.

### 4.2. Establishment of engineering methods

During the 1970s and 1980s, various methods and techniques were developed to improve the organization and reliability of software production.

Among the important developments identified by Sommerville are:

- Structured programming.
    
- Information hiding.
    
- Object-oriented development.
    
- Standardized modeling notations and development tools.
    

These techniques contributed to the development of more structured approaches to software construction and design.

Institutional development also advanced during this period. The IEEE Computer Society published its _Transactions on Software Engineering_ in 1972, and established a committee for software engineering standards in 1976.

The subsequent development of lifecycle standards, including ISO/IEC 12207 in 1995, contributed to a more formalized understanding of software lifecycle processes.

### 4.3. Agile development

An important change occurred in 2001 with the publication of the Manifesto for Agile Software Development.

Seventeen software development practitioners met at Snowbird, Utah, in February 2001, to establish an alternative to development approaches they considered excessively dependent on heavyweight processes and documentation.

The manifesto established four values:

1. Individuals and interactions over processes and tools.
    
2. Working software over comprehensive documentation.
    
3. Customer collaboration over contract negotiation.
    
4. Responding to change over following a plan.
    

Agile development emphasized collaboration, incremental delivery, continuous feedback, and adaptation to changing requirements.

These values do not eliminate the importance of engineering discipline, documentation, or planning. They establish priorities for organizing software development.

### 4.4. Contemporary Software Engineering

Modern Software Engineering addresses increasingly distributed systems, cloud infrastructure, security requirements, operational automation, and emerging computing technologies.

The latest SWEBOK release used in this lesson, version 4.0a (September 2025), reflects these developments through several changes:

- Software Architecture, Software Security, and Software Engineering Operations are recognized as dedicated Knowledge Areas.
    
- Agile and DevOps practices are integrated across multiple areas.
    
- Artificial intelligence, machine learning, and Internet of Things concepts are incorporated into the foundation knowledge areas.
    

These developments illustrate that Software Engineering is an evolving discipline whose methods and professional knowledge must adapt to changes in technology and the environments in which software operates.

**Historical references:** Sommerville (2016), Chapter 1, p. 19; Naur and Randell (1969), §§1–2 and §7.1, pp. 13–18 and 119–122; SWEBOK Guide v4.0a, Introduction, pp. xxxvii–xxxix; Agile Manifesto (2001).

## 5. Application of Software Engineering: A Safety-Critical Example

Sommerville presents a portable insulin pump control system as an example of an embedded software system (Chapter 1, §1.3.1, pp. 32–34).

The system collects information from a sensor, processes the measurements through a controller, calculates the required insulin dose, and generates commands for the delivery pump.

The textbook identifies two essential high-level requirements:

1. The system must be available to deliver insulin when required.
    
2. It must operate reliably and deliver the correct amount of insulin according to the current blood sugar level.
    

Its hardware architecture includes a sensor, controller, clock, pump, alarm, and display. The controller processes sensor readings and determines the pump commands.

The textbook's model also specifies that a single pulse from the controller produces one unit of insulin delivery. Consequently, the controller must generate the appropriate number of pulses to achieve the calculated dose.

This case demonstrates why Software Engineering requires more than implementing functionality. The development process must address requirements specification, system behavior, dependability, safety, and validation. Incorrect software behavior could directly compromise the intended operation of the medical device.

## 6. Conclusion

Software Engineering is an engineering discipline concerned with the systematic production, operation, and evolution of software systems. Its emergence was motivated by the increasing complexity of software and the inability of informal development practices to provide sufficiently predictable results for large projects.

Its objectives involve satisfying requirements, ensuring quality, managing complexity, controlling resources, and supporting long-term maintenance. Its scope consequently includes the entire software lifecycle, as well as the professional, managerial, economic, and technical knowledge required to produce dependable products.

Its historical evolution, from the concerns discussed at the 1968 NATO conference to contemporary cloud, Agile, DevOps, security, and AI-related practices, demonstrates that the discipline is continuously adapting while retaining its fundamental engineering purpose.

The central distinction to retain is that programming implements software functionality, whereas Software Engineering establishes the technical and organizational framework required to develop and sustain software products.

---

## 7. References and Exact Source Locations

The following references identify the material used in this lesson. Page numbers refer to the printed pagination of the corresponding editions.

### 7.1. Principal textbook

**Sommerville, I. (2016).** _Software Engineering_ (10th ed., Global Edition). Pearson.

- Chapter 1 — Introduction, pp. 17–42.
    
- §1.1 — Professional Software Development, pp. 19–21.
    
- §1.1.1 — Software Engineering, pp. 21–24.
    
- §1.1.2 — Software Engineering Diversity, pp. 24–26.
    
- §1.3.1 — An Insulin Pump Control System, pp. 32–34.
    

[Publisher's official book page](https://www.pearson.com/en-us/subject-catalog/p/software-engineering/P200000003258/9780133943238)

### 7.2. Professional body of knowledge

**IEEE Computer Society. (2025).** _Guide to the Software Engineering Body of Knowledge (SWEBOK Guide), Version 4.0a._

Exact sections used:

- Introduction to the Guide, pp. xxxvii–xl.
    
- §1 — What Is Software Engineering?, pp. xxxvii–xxxviii.
    
- Discussion of the relationship between engineering and computer science, p. xxxviii.
    
- Table I.1 — The 18 SWEBOK Knowledge Areas, p. xxxix.
    

[Download the official PDF](https://ieeecs-media.computer.org/media/education/swebok/swebok-v4.pdf)

[IEEE Computer Society — SWEBOK official page](https://www.computer.org/education/bodies-of-knowledge/software-engineering)

### 7.3. Historical primary source

**Naur, P., & Randell, B. (Eds.). (1969).** _Software Engineering: Report of a Conference Sponsored by the NATO Science Committee, Garmisch, Germany, 7th to 11th October 1968._ NATO Scientific Affairs Division.

Exact sections used:

- §1 — Background of Conference, p. 13.
    
- §2 — Software Engineering and Society, pp. 15–18.
    
- §7.1 — Software: The State of the Art, pp. 119–122.
    

[Access the complete conference report](http://homepages.cs.ncl.ac.uk/brian.randell/NATO/nato1968.PDF)

### 7.4. Standards and terminology

**IEEE. (1990).** _IEEE Std 610.12-1990: IEEE Standard Glossary of Software Engineering Terminology._

- Entry: Software Engineering, p. 67.
    
- Historical definition reproduced in SWEBOK v4.0a, p. xxxvii.
    
- The 1990 standard is superseded; it should not be presented as the current active edition.
    

[IEEE standard status](https://standards.ieee.org/ieee/610.12/855/)

**ISO/IEC/IEEE. (2017).** _ISO/IEC/IEEE 24765:2017 — Systems and Software Engineering: Vocabulary._

[Official standard information](https://www.iso.org/standard/71952.html)

### 7.5. Agile development

**Beck, K., et al. (2001).** _Manifesto for Agile Software Development._

[Official manifesto](https://agilemanifesto.org/)

[Official history of the manifesto](https://agilemanifesto.org/history)

---

## 8. Assessment

1. Explain the meaning of the systematic, disciplined, and quantifiable characteristics in the IEEE definition.
    
2. Establish the conceptual distinction between Computer Science, programming, and Software Engineering.
    
3. Explain why the software crisis contributed to the emergence of Software Engineering as a distinct discipline.
    
4. Identify the fundamental activities of a software process according to Sommerville.
    
5. Explain the relationship between software quality, economic constraints, and maintainability.
    
6. Describe the significance of the 1968 NATO conference and the subsequent evolution of the discipline.
    
7. Using the insulin pump system, explain why functional implementation alone is insufficient to establish software correctness and safety.
    

**Mastery criterion:** You should be able to explain the discipline, identify its boundaries, discuss its historical origins, and analyze why engineering methods are required for the development of dependable software products.