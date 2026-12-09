# Schedule

Classes meet Mondays, Wednesdays, and Fridays.

*Readings are due before Monday's lecture.*
*Labs are due the Tuesday after their Wednesday lab session.*
*The [3-2-1 worksheet](/reflections/README.md#the-3-2-1-worksheet) for the week's readings is due at Friday seminar.*
*Exams: Six-Week Exam (Friday, Week 6; Units 1–2), Twelve-Week Exam (Friday, Week 12; Units 3–4), and a cumulative Final Exam during finals week.*

> Instructor note: meeting dates are not filled in yet. Add them next to each meeting once the academic calendar is set.

The course starts with one failure and zooms out. Each unit widens the boundary of "the system": the model, the data, the humans, the whole system, and the ecosystem around it.

---

# Unit 1: When Automation Fails

*Why this unit: before any theory, you need a failure to explain. Everything later in the course is a tool for explaining it better.*

## Week 1: Anatomy of a Failure

### Learning Objectives
* I can describe what happened in the 2003 Patriot fratricides and list the factors investigators identified.
* I can explain the difference between a specification error and an implementation error, with an example of each.
* I can explain why "operator error" is rarely a complete explanation of an accident involving automation.

### Meetings
* Mon: Course introduction. The 2003 Patriot fratricides: what happened, minute by minute
    * How this course works: lecture, lab, case
    * First pass: what failed?
* Wed: Lab: [Python and Jupyter setup](/labs/lab00-setup.md) (ungraded)
    * Meet your lab partner
* Fri: Seminar: [Case 0: Patriot](/cases/case00-patriot.md), briefed by the instructor as a model case brief
    * Discussion: was it operator error?
    * Specification errors vs. implementation errors
    * Case-team sign-up

### Assignments
* **Reading:** Hawley, *Patriot Wars: Automation and the Patriot Air and Missile Defense System* (2017)
* **Lab:** [Lab 0: Setup](/labs/lab00-setup.md)


## Week 2: What Is AI? What Is Automation?

### Learning Objectives
* I can explain several competing definitions of "artificial intelligence" and why the definition matters.
* I can distinguish automation (following established rules) from autonomy (acting without human intervention), and say which one Patriot was.
* I can explain why automation acts on tasks, not jobs, using a historical example.
* I can use Bayes' rule to compute how many alerts from a detector are true positives at a given base rate.

### Meetings
* Mon: What is AI? What is automation?
    * Definitions from Dartmouth to today; the "AI effect"
    * Automation as rule-following: explicit and implicit specifications
    * Tasks, not jobs: containerization and the dockworkers
* Wed: Lab: [Base rates and alert fatigue](/labs/lab01-base-rates.md)
* Fri: Case 1: [ALPRs and surveillance networks](/cases/case01-alpr.md)

### Assignments
* **Reading:** Russell & Norvig, *AIMA* ch. 1 (excerpt); Wiener, "Some Moral and Technical Consequences of Automation" (1960)
* **Lab:** [Lab 1: Base rates and alert fatigue](/labs/lab01-base-rates.md)
* **Reflection 1:** [Automation in your community](/reflections/README.md#reflection-1-automation-in-your-community)


## Week 3: Trust, Assurance, and Human Values

### Learning Objectives
* I can explain the difference between trust and trustworthiness.
* I can explain verification vs. validation, and why testing shows the presence of problems but not their absence.
* I can explain what an assurance case is and why fielded military systems need one.
* I can read a confusion matrix and choose a classification threshold based on the costs of different errors.

### Meetings
* Mon: Trust, assurance, and the DoD AI Ethical Principles
    * Trusted vs. trustworthy
    * Policy → specification → system: validation and verification
    * Rules, standards, and principles: why values resist specification
* Wed: Lab: [Evaluating a classifier](/labs/lab02-evaluating-classifiers.md)
* Fri: Case 2: [Algorithmic management and automated promotion boards](/cases/case02-algorithmic-management.md)

### Assignments
* **Reading:** Kroll et al., "Unsafe at any AUC" (2026); DoD AI Ethical Principles (2020)
* **Lab:** [Lab 2: Evaluating a classifier](/labs/lab02-evaluating-classifiers.md)

---

# Unit 2: The Model

*Why this unit: start where a computer scientist looks first. What can testing a model tell us, and where does that stop?*

## Week 4: Beyond Accuracy: Confidence and Calibration

### Learning Objectives
* I can explain what it means for a model's confidence to be calibrated, and measure calibration.
* I can explain what "the model is 90% confident" does and does not mean.
* I can show uncertainty honestly to a decision-maker.

### Meetings
* Mon: What a model's score means: accuracy, confidence, and uncertainty
* Wed: Lab: [Calibration and uncertainty](/labs/lab03-calibration.md)
* Fri: Case 3: [Open vs. proprietary AI models](/cases/case03-open-vs-proprietary.md)

### Assignments
* **Reading:** Guo et al., "On Calibration of Modern Neural Networks" (2017), sections 1–3
* **Lab:** [Lab 3: Calibration and uncertainty](/labs/lab03-calibration.md)


## Week 5: When the World Changes

### Learning Objectives
* I can explain distribution shift and why a model tested in one environment can fail in another.
* I can detect distribution shift in a stream of model inputs without labels.
* I can explain why a high benchmark score may not mean a capability.

### Meetings
* Mon: Distribution shift and the limits of benchmarks
* Wed: Lab: [Monitoring for distribution shift](/labs/lab04-distribution-shift.md)
* Fri: Case 4: [AGI claims and "capabilities"](/cases/case04-agi-claims.md)

### Assignments
* **Reading:** Raji et al., "AI and the Everything in the Whole Wide World Benchmark" (2021)
* **Lab:** [Lab 4: Monitoring for distribution shift](/labs/lab04-distribution-shift.md)


## 🎉 Week 6: From Test Set to Fielding Decision

### Learning Objectives
* I can explain what test and evaluation can and cannot establish about an ML system before it is fielded.
* I can apply the Unit 2 lens to Patriot: how does a classifier behave when the mix of targets changes?

### Meetings
* Mon: From test set to fielding decision. Patriot through the Unit 2 lens.
* Wed: No lab. Six-Week Exam review
* Fri: **Six-Week Exam** (Units 1–2)

### Assignments
* **Reading:** None new. Review Weeks 1–5.

---

# Unit 3: The Data

*Why this unit: a model can only be as good as what its data measures. Zoom out from the model to where its inputs and labels come from.*

## Week 7: Measurement and Leakage

### Learning Objectives
* I can explain the difference between a construct and its measurement, and assess whether a measurement is valid.
* I can identify target leakage and explain why a model that leaks looks good in testing and fails in the field.
* I can explain why searching over many models without a holdout set overfits.

### Meetings
* Mon: What does data help us see? What does it hide?
* Wed: Lab: [Target leakage and overfitting](/labs/lab05-leakage.md)
* Fri: Case 5: [Does AI help science?](/cases/case05-ai-and-science.md)

### Assignments
* **Reading:** Jacobs & Wallach, "Measurement and Fairness" (2021); Kapoor & Narayanan, "Leakage and the Reproducibility Crisis in ML-based Science" (2023), sections 1–3
* **Lab:** [Lab 5: Target leakage and overfitting](/labs/lab05-leakage.md)


## Week 8: Bias, Fairness, and Their Limits

### Learning Objectives
* I can compute error rates for subgroups and state several group fairness metrics.
* I can explain why some fairness metrics cannot all be satisfied at once.
* I can describe the "abstraction traps" that make a fair model part of an unfair system.

### Meetings
* Mon: Bias, fairness, and their limits
* Wed: Lab: [Subgroup error rates and fairness metrics](/labs/lab06-fairness.md)
* Fri: Case 6: [Age assurance](/cases/case06-age-assurance.md)

### Assignments
* **Reading:** Buolamwini & Gebru, "Gender Shades" (2018); Selbst et al., "Fairness and Abstraction in Sociotechnical Systems" (2019)
* **Lab:** [Lab 6: Subgroup error rates and fairness metrics](/labs/lab06-fairness.md)
* **Reflection 2:** [Assessing a scientific claim](/reflections/README.md#reflection-2-assessing-a-scientific-claim)


## Week 9: Documenting Data and Models

### Learning Objectives
* I can write a model card and a datasheet for a model and dataset I have built.
* I can write a short assurance argument and mark the claims I cannot support.
* I can explain how a data system changes what an organization sees and manages.

### Meetings
* Mon: Data and decisions: documentation, dashboards, and what gets counted
* Wed: Lab: [Model cards and datasheets](/labs/lab07-model-cards.md)
* Fri: Seminar: [Project Cybersyn](/cases/case-cybersyn.md) (instructor-led). Optional case for larger sections: [War Data Platform](/cases/case11-war-data-platform.md)

### Assignments
* **Reading:** Mitchell et al., "Model Cards for Model Reporting" (2019); NIST AI RMF 1.0 (overview)
* **Lab:** [Lab 7: Model cards and datasheets](/labs/lab07-model-cards.md)

---

# Unit 4: The Humans

*Why this unit: every model is used by someone. Zoom out to the people who operate, supervise, and rely on it.*

## Week 10: Use, Misuse, and Disuse of Automation

### Learning Objectives
* I can define automation bias and complacency, and give an example of each.
* I can explain Bainbridge's "ironies of automation."
* I can propose design changes that support appropriate reliance on an automated aid.

### Meetings
* Mon: Humans and automation: use, misuse, disuse, abuse
* Wed: In-class exercise: automation bias with an unreliable decision aid (ungraded)
* Fri: Case 7: [AI companions and social media](/cases/case07-ai-companions.md)

### Assignments
* **Reading:** Bainbridge, "Ironies of Automation" (1983); Parasuraman & Riley, "Humans and Automation" (1997)


## Week 11: Autonomy and Meaningful Human Control

### Learning Objectives
* I can summarize the requirements DoD Directive 3000.09 places on autonomous weapon systems.
* I can explain the "moral crumple zone" and how it shifts blame onto human operators.
* I can argue whether a human in the loop is really in control when procedure determines their response.

### Meetings
* Mon: Autonomy, weapons, and meaningful human control. Patriot through the Unit 4 lens.
* Wed: Discussion: *WarGames* (1983) and the 1983 Petrov incident
* Fri: Case 8: [Human error, machine failure](/cases/case08-human-error.md)

### Assignments
* **Reading:** DoD Directive 3000.09, *Autonomy in Weapon Systems* (2023); Elish, "Moral Crumple Zones" (2019)
* **Reflection 3:** [Is full autonomy possible?](/reflections/README.md#reflection-3-is-full-autonomy-possible)
* **Extra credit:** [WarGames and Petrov](/reflections/README.md#extra-credit-wargames-and-petrov)

---

# Unit 5: The System

*Why this unit: by now you have seen failures that no single part explains. Systems thinking gives you the vocabulary for them.*

## 🎉 Week 12: Systems, Feedback, and Normal Accidents

### Learning Objectives
* I can describe a system in terms of stocks, flows, feedback, hierarchy, and emergence.
* I can explain Perrow's distinction between component failures and system accidents, including interactive complexity and tight coupling.
* I can show in simulation how a model's outputs can feed back into its own training data.

### Meetings
* Mon: What is a system? Why accidents are normal
* Wed: Lab: [Runaway feedback loops](/labs/lab08-feedback-loops.md)
* Fri: **Twelve-Week Exam** (Units 3–4)

### Assignments
* **Reading:** Perrow, *Normal Accidents*, ch. 3
* **Lab:** [Lab 8: Runaway feedback loops](/labs/lab08-feedback-loops.md)


## Week 13: System Safety, Control, and Security

### Learning Objectives
* I can explain why reliable components do not guarantee a safe system.
* I can draw a simple control structure (STAMP) for a system that uses an ML model.
* I can generate an adversarial example and run a simple membership inference attack, and explain what each means for fielding a model.

### Meetings
* Mon: System safety and control (STAMP). Security as a system property.
* Wed: Lab: [Adversarial examples and membership inference](/labs/lab09-security-privacy.md)
* Fri: Case 9: [Cybersecurity and rogue agents](/cases/case09-rogue-agents.md)

### Assignments
* **Reading:** Leveson, *Engineering a Safer World*, ch. 1–2
* **Lab:** [Lab 9: Adversarial examples and membership inference](/labs/lab09-security-privacy.md)
* **Reflection 4:** [Where is the boundary of an accident?](/reflections/README.md#reflection-4-where-is-the-boundary-of-an-accident)

---

# Unit 6: The Ecosystem

*Why this unit: systems are bought, governed, and sold. Zoom out one last time to vendors, policy, and markets.*

## Week 14: Governance, Markets, and "Capability"

### Learning Objectives
* I can explain what an internal algorithmic audit is and where it fits in the system life cycle.
* I can explain prompt injection and why it is hard to prevent in LLM-based agents.
* I can evaluate a vendor's capability claim and say what evidence would support it.

### Meetings
* Mon: Accountability, governance, and the AI "race"
* Wed: Lab: [Evaluating and red-teaming an LLM](/labs/lab10-llm-evaluation.md)
* Fri: Case 10: ["All legal uses" of AI](/cases/case10-all-legal-uses.md)

### Assignments
* **Reading:** Raji et al., "Closing the AI Accountability Gap" (2020); one reading on LLM evaluation (TBD)
* **Lab:** [Lab 10: Evaluating and red-teaming an LLM](/labs/lab10-llm-evaluation.md)
* **Reflection 5:** [Who benefits from the AI race?](/reflections/README.md#reflection-5-who-benefits-from-the-ai-race)

---

# Back to the Beginning

## Week 15: Patriot, Revisited

### Learning Objectives
* I can analyze one failure through all six lenses of the course and recommend whether, and how, a system like it should be fielded.

### Meetings
* Mon: Applying trustworthy AI: course wrap-up
* Wed: Synthesis workshop: [Patriot](/cases/case00-patriot.md) revisited. Teams take one lens each and brief it.
* Fri: Final exam review. SOFs.

### Assignments
* **News brief:** Last day to post your [AI news brief](/reflections/README.md#ai-news-brief)


## 📓 Finals Week: Final Assessment
* **Final Exam:** cumulative; date and time set by the Registrar
