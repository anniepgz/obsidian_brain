## 1. Computing as an Academic and Professional Domain

Computing is an overarching field encompassing the scientific, technological, and engineering disciplines concerned with computational systems and information processing.

According to _Computing Curricula 2020_ (ACM/IEEE), computing includes the design and construction of hardware and software, information management, algorithmic problem-solving, intelligent systems, and computational applications.

The report identifies several distinct disciplines within this domain:

- **Computer Science:** The theoretical and practical foundations of computation.
- **Software Engineering:** Systematic engineering methods for developing and maintaining software.
- **Computer Engineering:** Integration of hardware, software, and electronic systems.
- **Information Systems:** Application of computing technologies to organizational processes and information management.
- **Information Technology:** Implementation, administration, and maintenance of technological infrastructure.
- **Cybersecurity:** Protection of computational systems, networks, and information.
- **Data Science:** Extraction of knowledge from data through computational and analytical methods.

These disciplines share fundamental knowledge but differ in their objectives and professional responsibilities.

## 2. Informatics

Informatics is a scientific discipline concerned with the automated processing of representations. According to the _Informatics Reference Framework for School_ (Informatics for All, 2022), it investigates computational structures, processes, artifacts, systems, software design, applications, and their impact on society.

Its central concern is how real-world objects and phenomena can be represented digitally and processed through computational systems. 

For this syllabus, Informatics is treated as the scientific study of automated information processing, while Computing represents the broader family of technological disciplines.

## 3. Computer Science

Computer Science investigates the theoretical and practical foundations of computation. Its principal areas include algorithms, computational complexity, data structures, programming languages, computer architecture, and distributed computing.

Its emphasis lies in understanding computational principles and developing effective methods for solving problems.

Three particularly important concepts are:

- **Abstraction:** Representing a problem or system through simplified models that preserve relevant characteristics while omitting unnecessary details.
- **Algorithms:** Designing finite sequences of computational operations capable of solving defined problems.
- **Computational complexity:** Analyzing the resources required by algorithms, particularly execution time and memory consumption.

For instance, searching for an element in a sorted array can be accomplished using binary search, which has a worst-case time complexity of (O(\log n)), rather than examining every element sequentially.

The investigation of algorithmic correctness and complexity belongs fundamentally to Computer Science, independently of the programming language eventually selected for implementation.

## 4. Software Engineering

Software Engineering is an engineering discipline concerned with applying rigorous methods to the design, construction, verification, operation, and maintenance of software products.

Unlike an exclusively algorithmic or computational perspective, it considers the complete engineering process and the conditions under which software must operate and evolve.

Its principal concerns include requirements engineering, software architecture, design, implementation, testing, quality assurance, project management, and maintenance.

The distinction between Software Engineering and Computer Science is particularly evident in professional projects: Computer Science provides important theoretical foundations, whereas Software Engineering applies relevant knowledge within an organized process that considers technical constraints, quality, cost, collaboration, and long-term operation.

## 5. Programming

Programming is the activity of expressing computational solutions through instructions written in a programming language so that they can be executed by a computer.

It involves algorithm implementation, source-code development, debugging, and the verification of program behavior.

Programming languages such as C, C++, Java, Python, and JavaScript provide different mechanisms for expressing computational logic and organizing software.

Programming is fundamental to both Computer Science and Software Engineering, but it does not independently encompass either discipline.

The distinction is particularly important in professional development. The ACM/IEEE/AAAI _Computer Science Curricula 2023_ identifies two major dimensions separating programming from Software Engineering:

- **Time:** Engineered software must remain functional and adaptable throughout its expected lifetime, accommodating changes in requirements, dependencies, platforms, and technologies.
- **People:** Software Engineering generally involves collaboration, communication, code reviews, and coordination among multiple developers.

Consequently, producing a program that works under its initial conditions does not necessarily mean that a maintainable and dependable software product has been engineered.

## 6. Comparative Analysis

|Aspect|Informatics|Computer Science|Software Engineering|Programming|
|---|---|---|---|---|
|Nature|Scientific discipline|Academic discipline|Engineering discipline|Technical activity|
|Primary focus|Automated information processing|Foundations of computation|Development and evolution of software products|Implementation of computational instructions|
|Principal methods|Information representation and computational modeling|Mathematical analysis, abstraction, and algorithms|Requirements, design, verification, and maintenance|Programming languages, debugging, and testing|
|Main concern|How information is represented and processed|How computational problems can be solved|How reliable software products can be engineered|How computational solutions are implemented|

Computing encompasses these areas and other related disciplines.

```
flowchart TD
    A["COMPUTING"] --> B["Computer Science"]
    A --> C["Software Engineering"]
    A --> D["Computer Engineering"]
    A --> E["Information Systems and IT"]

    B --> F["Algorithms and Computational Theory"]
    B --> G["Programming Languages"]
    F --> C
    G --> C

    H["Programming"] --> I["Implementation"]
    I --> C
    I --> B

    J["Informatics"] -.-> A
    J -.-> B
```

_Conceptual representation: the disciplines overlap and exchange knowledge; the diagram does not establish a strict academic hierarchy._

## 7. Practical Application: University Enrollment System

Consider the development of a university enrollment application that manages students, courses, academic records, and timetable restrictions.

Each field contributes differently:

|Field|Contribution|
|---|---|
|Informatics|Defines how academic information and relationships are represented and processed.|
|Computer Science|Develops the algorithms required for operations such as timetable conflict detection and data processing.|
|Programming|Implements these algorithms and system functionality using a programming language.|
|Software Engineering|Establishes requirements, architecture, development procedures, testing, security, and maintenance.|
|Computing|Encompasses the broader technological environment, including hardware, software, databases, and networks.|

For example, detecting overlapping class schedules requires an algorithm that compares time intervals. Computer Science provides the computational reasoning, programming implements the solution, and Software Engineering ensures that the functionality integrates correctly into the complete application and remains maintainable.

This demonstrates that the disciplines are complementary rather than interchangeable.

---

