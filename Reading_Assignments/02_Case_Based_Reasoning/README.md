# Reading Assignment 02 – Case-Based Reasoning

## Paper Details

- **Title:** A Tutorial on Case-Based Reasoning
- **Authors:** Julie Main, Tharam Dillon and Simon Shiu
- **Publication:** Soft Computing in Case Based Reasoning
- **Year:** 2001
- **Publisher:** Springer-Verlag

## 1. Introduction

Case-Based Reasoning (CBR) is an Artificial Intelligence problem-solving methodology that uses previous experiences to solve new problems.

Instead of developing a solution entirely from scratch, a CBR system retrieves similar past cases and modifies their solutions according to the current problem.

## 2. What is a Case?

A case represents a previously encountered problem or experience.

A case generally contains:

- Problem description
- Environmental conditions
- Relevant features
- Previously applied solution
- Outcome and degree of success or failure

The collection of stored cases is known as the case base.

## 3. Architecture of CBR

The two major reasoning components are:

- Case Retriever: Finds relevant cases from the case base.
- Case Reasoner: Examines retrieved cases and adapts their solutions.

flowchart LR
    A[New Problem] --> B[Case Retriever]
    C[Case Base] <--> B
    B --> D[Case Reasoner]
    D --> E[Derived Solution]

## 4. Case-Based Reasoning Process

The overall reasoning process can be summarized using four stages:

| Stage | Description |
|---|---|
| Retrieve | Identify similar previous cases |
| Reuse | Apply or adapt a previous solution |
| Revise | Evaluate and modify the proposed solution |
| Retain | Store useful new experiences |

flowchart TD
    A[New Problem] --> B[Retrieve Similar Cases]
    B --> C[Reuse and Adapt]
    C --> D[Evaluate and Revise]
    D --> E[Retain Experience]
    E --> F[Case Base]
    F --> B
## 5. Case Representation and Indexing

Case representation determines how previous experiences are stored.

Cases may be represented using attributes, feature vectors or structured knowledge representations.

Case indexing assigns relevant indices to cases so that appropriate experiences can be retrieved efficiently.

Effective indices should be relevant, predictive and useful for future problem-solving.

## 6. Case Retrieval Techniques

| Technique | Description |
|---|---|
| Nearest Neighbor | Retrieves cases based on weighted feature similarity |
| Inductive Retrieval | Uses hierarchical structures to reduce the search space |
| Knowledge-Guided Retrieval | Uses domain knowledge to identify important features |
| Validated Retrieval | Retrieves potentially relevant cases and validates their suitability |

## 7. Case Adaptation

Case adaptation modifies a retrieved solution to satisfy the requirements of the current problem.

The adaptation process identifies differences between the previous and current cases and makes appropriate changes to the solution.

Adaptation may involve modifying existing solution components or reconstructing parts of the solution.

## 8. Learning and Maintenance

CBR systems learn by recording new problems, solutions and outcomes.

Case-base maintenance involves:

- Adding useful new cases.
- Removing redundant or outdated cases.
- Resolving conflicting cases.
- Improving retrieval efficiency.
- Maintaining sufficient problem-space coverage.

A larger case base may improve coverage but can increase retrieval time.

## 9. Role of Soft Computing

### Fuzzy Logic

Handles imprecise information and supports similarity measurement using linguistic and numerical features.

### Neural Networks

Assist in feature processing, case classification and retrieval.

### Genetic Algorithms

Can support optimization and case adaptation.

## 10. Applications

- Legal reasoning
- Medical diagnosis
- Engineering design
- Help desk support
- Communication network fault management
- Financial forecasting
- Manufacturing
- Job shop scheduling
- Food planning
- Environmental problem-solving

## 11. Advantages

- Reuses previous experiences.
- Reduces knowledge acquisition effort.
- Supports incremental learning.
- Handles incomplete or imprecise information.
- Helps avoid previously encountered failures.
- Provides explanations using similar past cases.

## 12. Limitations

- Depends on the availability and quality of previous cases.
- Retrieval becomes more difficult as the case base grows.
- Adaptation may require additional domain knowledge.
- Less suitable when problems do not recur or past experiences are not relevant.

## 13. Conclusion

Case-Based Reasoning provides an experience-driven approach to intelligent problem-solving. By retrieving, adapting and retaining previous cases, a CBR system can improve its knowledge over time and reduce the effort required to solve recurring problems.

## Reference

Main, J., Dillon, T., and Shiu, S. (2001). A Tutorial on Case-Based Reasoning. In Soft Computing in Case Based Reasoning, Springer-Verlag, pp. 1–28.
