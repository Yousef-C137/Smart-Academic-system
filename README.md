# Smart Academic Advisor Ontology

An OWL 2 ontology built in Protégé that automates university academic advising and course prerequisite verification using Description Logic (DL) and Semantic Web Rule Language (SWRL) reasoning.

---

## 1. Project Idea & Motivation
In university academic advising, verifying whether a student meets the prerequisites for advanced courses requires checking student enrollment, exam scores, passing thresholds, and course dependencies. 

The **Smart Academic Advisor** models these academic entities in a formal semantic knowledge base and uses automated reasoning to:
1. Evaluate numeric grade thresholds (`score >= 50`).
2. Chain SWRL rules to infer passed courses and advanced course eligibility (`EligibleForAI`).
3. Infer direct student–instructor relationships (`hasCourseInstructor`).
4. Answer dynamic advising queries using Description Logic (DL) queries without procedural application code.

---

## 2. Ontology Overview

### Class Hierarchy
* `Person`
  * `Student`
    * `EligibleForAI` *(Inferred class via SWRL chaining)*
  * `Instructor`
* `Course`
  * `AICourse`
  * `PrerequisiteCourse`
* `AssessmentAttempt`
  * `PassingAttempt` *(Defined class: `AssessmentAttempt and (score some xsd:integer[>= 50])`)*

### Object Properties
| Property | Domain | Range | Description |
| :--- | :--- | :--- | :--- |
| `enrolledIn` | `Student` | `Course` | Links a student to a course they are taking. |
| `taughtBy` | `Course` | `Instructor` | Links a course to its teaching instructor. |
| `hasCourseInstructor` | `Student` | `Instructor` | *(Inferred)* Links a student to their course instructor. |
| `byStudent` | `AssessmentAttempt` | `Student` | Links an exam/assessment attempt to the student. |
| `forCourse` | `AssessmentAttempt` | `Course` | Links an exam/assessment attempt to the course. |
| `passedCourse` | `Student` | `Course` | *(Inferred)* Indicates the student passed the course. |
| `requiresPrerequisite` | `Course` | `PrerequisiteCourse` | Defines prerequisite dependencies between courses. |

### Data Properties
* `score` (`AssessmentAttempt` → `xsd:integer`): Numeric grade achieved on an assessment attempt.

### SWRL Rules
1. **`PassThresholdRule`**
   ```swrl
   PassingAttempt(?a) ^ byStudent(?a, ?s) ^ forCourse(?a, ?c) -> passedCourse(?s, ?c)
