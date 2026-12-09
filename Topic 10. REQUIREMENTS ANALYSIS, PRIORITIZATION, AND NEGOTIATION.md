## 1. Requirements Analysis

Requirements analysis is the activity of examining collected requirements to determine their meaning, feasibility, consistency, dependencies, and relevance to the proposed system.

Its purpose is to transform initially collected stakeholder expectations into a coherent set of requirements suitable for specification and subsequent development.

During analysis, requirements engineers examine several aspects:

- **Completeness:** Whether all necessary requirements have been identified.
- **Consistency:** Whether requirements contradict one another.
- **Feasibility:** Whether requirements can be implemented within the available technical, economic, and organizational constraints.
- **Clarity:** Whether requirements have an unambiguous interpretation.
- **Dependencies:** Whether implementing one requirement depends on another.
- **Necessity:** Whether each requirement contributes to an actual stakeholder or system need.

For example, a university may request that students enroll in courses while also requiring that enrollment be restricted to students who have completed specific prerequisites. These requirements must be analyzed together to establish their logical relationship and prevent contradictory system behavior.

**Reference:** Sommerville (2016), _Software Engineering_, 10th Edition, Chapter 4, §4.3, pp. 113–114; IREB (2026), CPRE Foundation Level Syllabus v3.3.0, §3.8, pp. 29–30.

## 2. Requirements Prioritization

Not all requirements possess the same importance or urgency. Requirements prioritization establishes their relative significance to determine which should receive attention first or be included in particular development increments.

Common prioritization criteria include:

|Criterion|Consideration|
|---|---|
|Business value|Contribution to organizational objectives and stakeholder needs.|
|Urgency|How soon the requirement must be implemented.|
|Implementation effort|Estimated resources and development time.|
|Dependencies|Whether other requirements depend on its implementation.|
|Risk|Consequences of postponing or failing to implement it.|

The IREB CPRE Foundation Level Syllabus (2026), §6.8, p. 44, identifies prioritization as a process based on assessing requirements against selected criteria.

### 2.1. MoSCoW Prioritization

One widely used technique is MoSCoW, which divides requirements into four categories:

|Category|Meaning|
|---|---|
|**Must Have**|Essential requirements without which the system or release would be unacceptable.|
|**Should Have**|Important requirements that should be implemented but are not strictly essential for the current release.|
|**Could Have**|Desirable functionality that can be included when resources permit.|
|**Won't Have (this time)**|Requirements explicitly excluded from the current release, potentially for future consideration.|

For example, in a university enrollment system, student authentication and course registration would be Must Have requirements, whereas a personalized academic statistics dashboard might be classified as Could Have.

The classification helps development teams allocate resources and establish realistic release scopes.

**Reference:** IREB (2026), §6.8, p. 44; Hong Kong Digital Policy Office, _Practice Guide for Scoping and Planning of Large-scale IT System Development Projects_, Appendix A, MoSCoW Prioritisation.

## 3. Requirements Negotiation

Requirements negotiation is the process of resolving disagreements between stakeholders and establishing an acceptable set of requirements.

Conflicts commonly arise because stakeholders have different objectives, responsibilities, expectations, and priorities.

For example, university administrators may request extensive student information during enrollment to support administrative procedures, while students may prefer collecting only the information strictly necessary to complete registration.

Both perspectives represent legitimate interests that must be considered during requirements negotiation.

### 3.1. Conflict Resolution Process

According to the IREB CPRE Foundation Level Syllabus (2026), §4.3, p. 34, conflict resolution involves four activities:

1. **Conflict identification:** Recognize incompatible requirements or stakeholder expectations.
    
2. **Conflict analysis:** Investigate the origin, implications, and interests associated with the disagreement.
    
3. **Conflict resolution:** Establish an acceptable decision through an appropriate resolution technique.
    
4. **Documentation:** Record the decisions and their justification.
    

Common resolution techniques include agreement, compromise, voting, overruling by an authorized decision-maker, and defining alternative solution variants.

The objective is not necessarily to satisfy every stakeholder preference. It is to establish a consistent and feasible set of requirements that adequately represents the project's objectives.

## 4. Relationship Between the Three Activities

Requirements analysis, prioritization, and negotiation are interconnected activities within Requirements Engineering.

```
flowchart TD
    A["Collected Requirements"]
    B["Requirements Analysis"]
    C["Requirements Prioritization"]
    D["Stakeholder Negotiation"]
    E["Agreed Requirements"]
    F["Requirements Specification"]

    A --> B --> C --> D --> E --> F
    D -.->|"Unresolved conflicts"| B
    C -.->|"Priority reassessment"| B
```

In practice, these activities are iterative. New information, technical limitations, or stakeholder disagreements may require previously analyzed and prioritized requirements to be reconsidered.

Sommerville (2016), Chapter 4, §4.3, pp. 113–114, presents prioritization and negotiation as part of an iterative requirements elicitation and analysis process.