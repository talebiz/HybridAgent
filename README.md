# Hybrid Inference Agent for Access Control

This repository contains the implementation of a **Hybrid Inference Agent**, developed as part of the Artificial Intelligence course at Sharif University of Technology (Fall 1404-1405). 

The agent is designed to overcome the strict limitations of Propositional Logic by leveraging the expressive power of First-Order Logic (FOL). It operates as an automated access control system that evaluates complex organizational rules (e.g., project memberships, supervision hierarchies, safety protocols) to grant or deny access to specific rooms and secure labs.

## 🧠 System Architecture

The core of the agent relies on a two-layer logic architecture:

1. **First-Order Logic (FOL) Layer (Grounding):** 
   * Manages generalized rules and translates them into specific propositional facts (Grounding) using Unification and Forward Chaining.
2. **Propositional Logic Layer (Decision Making):** 
   * Evaluates momentary environmental facts against the grounded rules.
   * Utilizes a strict Resolution algorithm to check for contradictions and finalize the access decision.

The final access decision is logically evaluated based on the absence of blocking constraints and the presence of at least one valid permission:
$$\text{Decision} = (\neg \text{BlockingRules}) \land (\bigvee \text{GrantingRules})$$

## 📖 Ontology & Knowledge Base

The system's Knowledge Base (KB) strictly enforces a predefined ontology:
* **Roles:** `Student`, `Professor`, `Dean`.
* **Attributes:** `HasID`, `PassedSafetyCourse`, `IsSecureLab`.
* **Relationships:** `MemberOf`, `ProjectRoom`, `Mentor`, `Office`.
* **State Variables:** `InRoom`, `DoorOpen`, `Emergency`.
* **Query Goal:** `CanAccess`.

### Access Rules
* **Blocking Rules (Absolute Priority):** 
  * Access is immediately denied during an `Emergency` or if the door is explicitly closed (`¬DoorOpen`).
* **Granting Rules:** 
  * **Administrative:** The Dean has access to all rooms. Professors have access to their assigned offices.
  * **Academic/Project:** Students can access project rooms if they possess an ID and are official members of the project.
  * **Supervision Override:** Students may enter a room (even lacking specific credentials) if their direct Mentor is currently physically present in that room.
  * **Secure Labs:** Unsupervised entry into a secure lab requires an ID and successful completion of a safety course.

## ✨ Advanced Features (Bonus Implementations)

* **Contradiction Detection:** The engine scans the knowledge base for logical impossibilities (e.g., `DoorOpen(Lab2)` and `¬DoorOpen(Lab2)` existing simultaneously) and flags KB contradictions before attempting inference.
* **Large-Scale Cost Reasoning:** Includes a performance benchmarking module that simulates a university environment with roughly 45,000 generated facts. The benchmark tracks execution times, demonstrating that FOL grounding introduces significantly higher computational costs compared to propositional resolution.

## 🚀 Usage & Examples

The system is implemented in Python and executed via Jupyter Notebook (`.ipynb`). 

### Running a Query
Load the facts into the agent and query for access:

```python
from engine import HybridAgent, Sentence

# 1. Initialize Agent and Load Rules
agent = HybridAgent()
agent.load_rules(all_rules)

# 2. Define Momentary Facts
initial_facts = [
    Sentence("Student", ["Alice"]),
    Sentence("HasID", ["Alice"]),
    Sentence("Professor", ["DrSmith"]),
    Sentence("Mentor", ["DrSmith", "Alice"]),
    Sentence("InRoom", ["DrSmith", "Lab2"]),
    Sentence("IsSecureLab", ["Lab2"]),
    Sentence("DoorOpen", ["Lab2"])
]
agent.load_facts(initial_facts)

# 3. Evaluate Access
result = agent.can_access("Alice", "Lab2")

```
### Explainability (Console Output)

```
--- Query: CanAccess(Alice, Lab2) ---
Layer 1: FOL Grounding
	Active Blocking Rules:
		None
	Active Granting Rules:
		+ Supervision
Layer 2: Propositional Resolution with ¬
	...
ACCESS GRANTED  (contradiction when assuming ¬Decision)
Final Result: True
```
