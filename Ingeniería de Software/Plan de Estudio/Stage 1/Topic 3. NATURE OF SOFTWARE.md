## 1. Nature of Software

Software is an intangible and abstract product composed of computer programs and their associated elements, developed to perform specific computational tasks or support particular operations.

Unlike physical products, software is not constrained by the mechanical properties of materials or physical manufacturing processes. Its complexity arises primarily from the logical relationships between components, the number of possible execution states, and the interactions between different system elements.

According to Ian Sommerville (_Software Engineering_, 10th Edition, Chapter 1, §1.1, pp. 18–20), software systems can become extremely complex because they are not subject to the same physical constraints as hardware. Their structure and behavior can evolve considerably, making them difficult to understand and modify.

### 1.1. Fundamental characteristics

Software has several characteristics that distinguish it from traditional physical products:

- **Intangible nature:** Software does not possess a physical form. Its structure and functionality are represented through digital instructions, data, and logical relationships.
- **Engineered rather than manufactured:** Software is created through analysis, design, programming, and verification. Producing additional copies does not require repeating the original development process.
- **High complexity:** Software can contain numerous interconnected components, dependencies, and execution paths. Complexity increases as systems grow and acquire additional functionality.
- **Evolvability:** Software can be modified to accommodate new requirements, correct defects, or adapt to technological changes. These modifications can also introduce new defects or structural difficulties.
- **Application dependency:** Software characteristics and engineering requirements depend on its intended use. A real-time control system, for example, has different operational requirements from an interactive entertainment application.

These characteristics explain why software development requires specific engineering practices rather than simply reproducing techniques used in physical manufacturing.

## 2. Components of a Software Product

Software should not be understood exclusively as source code. A professionally developed software product includes several elements required for its execution, configuration, operation, and maintenance.

These elements include:

|Component|Description|
|---|---|
|Programs|Executable instructions that implement the system's functionality.|
|Configuration data|Information defining how programs and system components must operate in a particular environment.|
|Software libraries|Reusable code and dependencies that provide functionality to applications.|
|System documentation|Technical information describing the architecture, structure, and internal operation of the system.|
|User documentation|Instructions and information explaining how users interact with the software.|
|Support resources|Associated websites and materials providing installation instructions, product information, and updates.|

A professional software product may consist of multiple programs, configuration files, dependencies, and documentation rather than a single executable application.

The relationship between these components is essential: executable programs provide functionality, while configuration, dependencies, and documentation support their correct installation, operation, and maintenance.

## 3. Classification of Software

Software can be classified according to different criteria, particularly its distribution model and the type of application it implements.

### 3.1. Classification according to distribution and ownership

Sommerville identifies two principal categories of software products:

**1. Generic Software Products**

These are developed by an organization for distribution to a general market. The developing organization determines and controls the product specification.

Examples:

- Microsoft Office.
- Database management applications.
- Graphic design software.
- General-purpose project management applications.

**2. Customized (Bespoke) Software**

These systems are commissioned by a particular customer and developed according to their specific requirements. In this case, the customer generally controls the software specification.

Examples:

- An air traffic control system developed for a particular authority.
- A specialized industrial control system.
- A custom application for managing an organization's internal processes.

The distinction is not absolute. Some enterprise products use a generic software platform that is subsequently configured and adapted to satisfy the requirements of individual organizations. Enterprise Resource Planning (ERP) systems are a representative example.

### 3.2. Classification according to application type

Another classification is based on the software's purpose and operational characteristics. Sommerville (§1.1.2, pp. 24–26) identifies eight application categories:

|Type|Description|Example|
|---|---|---|
|Stand-alone applications|Operate locally on personal computers or mobile devices, without necessarily requiring network connectivity.|CAD software, desktop applications.|
|Interactive transaction-based applications|Process user requests through remote systems, frequently interacting with databases.|E-commerce and online banking.|
|Embedded control systems|Control and manage hardware devices.|Automotive braking systems and microwave controllers.|
|Batch processing systems|Process large collections of input data to generate corresponding outputs.|Payroll and periodic billing systems.|
|Entertainment systems|Provide interactive experiences primarily intended for entertainment.|Video games.|
|Modeling and simulation systems|Represent and simulate physical processes or complex situations.|Scientific simulations.|
|Data collection and analysis systems|Collect information from external environments and process or transmit it for analysis.|Environmental monitoring systems.|
|Systems of systems|Integrate several independent software systems into a larger operational environment.|Enterprise systems combining ERP, databases, and specialized applications.|

These categories are not mutually exclusive. A software product may combine characteristics of several application types.

The classification is important because different software systems require different engineering approaches. For instance, embedded safety-critical systems demand extensive verification and validation, whereas interactive web applications generally benefit from iterative development and frequent user feedback.

**Reference:** Sommerville (2016), Chapter 1, §1.1.2, pp. 24–26.

## 4. Software Quality Characteristics

Although the specific characteristics required depend on the application's purpose, Sommerville identifies four essential attributes of professional software (Chapter 1, §1.1, p. 22):

|Attribute|Technical meaning|
|---|---|
|Acceptability|The software must be understandable, usable, and compatible with the intended users' environment.|
|Dependability and security|The system must provide appropriate reliability, safety, and protection against unauthorized access or damage.|
|Efficiency|Computational resources must be used appropriately, considering processing time, responsiveness, and resource consumption.|
|Maintainability|The software must permit modifications and evolution as requirements change.|

These characteristics represent quality objectives rather than identical requirements for every software product. Their relative importance depends on the system's application domain. For example, safety is particularly critical in aircraft control software, while responsiveness and interaction quality are fundamental in entertainment applications.

