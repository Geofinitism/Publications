# Lesson: The Geometry of Interaction

**Monograph:** M34  
**Author:** Kevin R. Haylett  
**Colleges:** Attralucian Studies · Machine Intelligence · Language Dynamics  
**Pillars:** P3, P4 (primary) · P2, P1 (secondary)

---

## Overview

This lesson builds fluency with the geometric vocabulary of M34: the person's Dynamic Semantic Lattice, the projection cone, the response sphere S(c, r), the compound context C_{n+1} = C_n ⊕ R_n ⊕ P_{n+1}, and the Part II ideas of the measuring window, the imputed measuring window and coupled convergence. The geometry is explicitly illustrative. Exercises ask you to use it to read interactions, and to say clearly what it does not establish.

---

## Section I: Scale and the Three Spheres

### Exercise 1 — Reproduce the Scale Comparison

(a) Using the Appendix A assumptions (30,000 word encounters/day, 60 years, 365.25 days/year; 11.25 trillion training word equivalents), compute the lifetime encounters, the exposure ratio Q and the diameter ratio D = Q^{1/3}.

(b) Recompute D for w = 10,000 and for k = 0.5 word equivalents per token. Explain why the cube root makes the *physical* comparison less sensitive than the raw ratio.

(c) State in one sentence what Chapter 1 does and does not claim about this ratio (hint: "not a measure of meaning"; "exposure is not equivalent to understanding").

### Exercise 2 — Label the Quantities ★

Appendix A labels quantities R (reported), A (adopted illustrative) or D (derived). Pick five quantities and justify each label. Then choose one value you would want to replace with a measured quantity, and describe what chain of measure would be needed.

### Exercise 3 — Three Spheres

Describe, in your own words and without a diagram, the three spheres of Figure 3.1 (personal resource, LLM resource, response sphere) and the role of the cone. Why does the chapter insist that "possible responses" is *not* a measured volume of stored words?

---

## Section II: The Feedback System

### Exercise 4 — Reading the Notation

(a) Write out C₁, R₁, C₂, R₂, C₃ for a three-exchange conversation using C_{n+1} = C_n ⊕ R_n ⊕ P_{n+1}.

(b) Why is ⊕ described as ordered composition rather than algebraic addition? Give a two-prompt example in which swapping the order plausibly changes the constraint on the next response.

(c) Appendix B writes C_n = W_n(H_n, B_n) for practical systems. Name two things that could fall in B_n and one reason W_n might drop part of H_n.

### Exercise 5 — Growing Chain, Contracting Sphere

(a) With r_n halving each step, confirm the relative volumes 100, 12.5, 1.5625, 0.1953125 per cent.

(b) The chapter says these are "geometrical calculations, not measured reductions in response diversity". Describe a measurement you would need to claim an actual reduction in response diversity (see Appendix C: fixed model, configuration and initial prompt; repeated continuations; a declared representation and distance measure).

(c) Give an example in which the chain grows but the response sphere *expands* or *moves* rather than contracts.

### Exercise 6 — Nesting and Cones ★★

Using Appendix B: (a) state the condition ‖c_{n+1} − c_n‖ + r_{n+1} ≤ r_n for nesting, and construct a numerical case in which the new sphere has a smaller radius but is *not* contained in the old one; (b) compute the tangent-cone half-angle for r = 1, ‖c − p‖ = 5; (c) explain why a narrower sphere at fixed distance gives a narrower cone.

---

## Section III: Language as Constraint — One Geometry, Many Domains

### Exercise 7 — Pronouns and Positions

Take the four openings of Figure 7.1 ("Explain the equation", "Can you teach me?", "Can we explore it together?", "I question your interpretation"). For each, state the subject, the role of the model, and the referential positions introduced. Then trace Figure 7.2's collaborative pronouns ("we", "our") through one more exchange.

### Exercise 8 — The Same Distinction in Five Domains

Chapters 8–11 apply one geometry to relationships, consciousness, mathematics, religion and history. For each domain, write one sentence naming the *constraint-carrying language* (e.g. address and pronouns; first-person questions; definitions and stopping conditions; "we/our" within a tradition; choice of explanatory centre) and one sentence naming what coherence in that region does **not** establish.

### Exercise 9 — Mathematics: Optimal Relative to the Constraint

(a) Verify n sin(π/n) < π < n tan(π/n) for n = 6 and n = 12.

(b) Chapter 10 notes that using π in the trigonometric bounds is not itself an independent procedure for computing π. Explain the point and name a bisection-and-square-root route that avoids it.

(c) Explain why "optimal path" in §10.2 means suited to the interaction's constraints rather than globally optimal, and why coherence in the chosen region does not guarantee validity.

### Exercise 10 — Testimony versus Repetition

In §11.2 a source introduced into context "may be new evidence" while elaboration of an earlier response "may merely extend the same linguistic construction". Design a short historical-question conversation (say, three exchanges) in which the person introduces a document, and mark which turns add testimony and which only repeat.

---

## Section IV: Two People, One Resource, and Operating the Filter

### Exercise 11 — Independence of Overlaps

Figure 12.2 shows three arrangements. For each, describe a pair of people and a pair of questions that could realise it, and say what would make you doubt the realisation.

### Exercise 12 — Same First Prompt

Both Person A and Person B begin with "Are you conscious?" (Figure 12.3). Write four more exchanges for each person that develop different constraints. What does the chapter say it does *not* attribute exclusively to the person (hint: response generation and system context can vary)?

### Exercise 13 — Operating the Filter

Chapter 13 describes exploring, holding, extending and refocusing. (a) Take a conversation of your own and mark each stage. (b) Identify one definition or assumption that stabilised without being explicitly considered; decide whether to retain, examine or challenge it. (c) When would a separate conversation help, and what might still carry over?

---

## Section V: Part II — Empathy, Measuring Window and Coupled Convergence

### Exercise 14 — Reconstruction, Not Transfer

Using §15.1: when someone describes a painful event, what does the second person's own measuring window and history contribute to their reconstruction? Why does the chapter say empathy is "not exhausted by this representation" and need not assume similarity?

### Exercise 15 — The Imputed Window

(a) Define the imputed measuring window in your own words and explain why it is drawn dashed.

(b) Trace "She missed him" → "I missed you" → "We missed each other". What changes in the grammatical positions of person and model at each step?

(c) The chapter says imputation "need not be deliberate" and that emotional engagement does not imply belief the system has a human-like window. State two ways this protects the reader from being assigned a psychological state.

### Exercise 16 — Coupled Convergence Notation ★★

Given M_{n+1} = U_n(M_n, R_n, E_n) and P_{n+1} = G_n(H_n, R_n, M_{n+1}, E_n): (a) name each symbol; (b) explain what is *not* claimed (no fitted psychological model; U_n and G_n unopened); (c) construct a four-exchange narrative in which linguistic convergence continues while interpretative convergence reverses after a surprising response.

### Exercise 17 — Three Relations

Appendix C.1 separates linguistic consistency, interpretative consistency and experiential correspondence. Give an example in which the first two are high and explain why the third is not thereby measured. Then say what separate observations or chain of measure would be needed to investigate it.

### Exercise 18 — Design a Matched-Prompt Study ★★★

Following §19.2 and Appendix C, design a study that varies grammatical position (third-person description, second-person address, first-person continuation) while holding subject matter approximately constant. Specify: model and configuration; initial prompt set; number of repeated continuations; the representation and distance measure you would declare for linguistic properties; how (with consent) reader interpretations would be collected; and which claims from M34 the study could and could not support. Write about 400–600 words and include a completed list of what remains unmeasured.

---

## Reference: Key Notation

| Symbol | Meaning |
|---|---|
| DSL | Dynamic Semantic Lattice |
| S_n = S(c_n, r_n) | Response sphere with centre c_n and radius r_n |
| C_{n+1} = C_n ⊕ R_n ⊕ P_{n+1} | Ordered compound context |
| R_n ~ F(C_n) | Response operation (F unopened) |
| H_n | Ordered interactional record |
| M_n | Person's developing conception of the interlocutor |
| E_n | Other experiential material available to the person |
| U_n, G_n | Unopened update and generation operations |
| Q = kt / (365.25 w y), D = Q^{1/3} | Exposure ratio and diameter ratio |
