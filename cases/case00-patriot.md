# Case 0: The 2003 Patriot Fratricides

*Week 1 · Instructor example · Anchor case for the whole course*

During the 2003 invasion of Iraq, the Army's Patriot air and missile defense system shot down two friendly aircraft: a British Tornado and a U.S. Navy F/A-18. In the Tornado engagement, on 22 March 2003, the system classified a returning RAF jet as an incoming anti-radiation missile. A Patriot battery fired, and both crew members were killed.

No single thing broke. The RAF Board of Inquiry pointed to a combination of factors, including how the system classified targets, the rules for firing, and the batteries operating in an automatic mode.

John Hawley, an Army engineering psychologist with decades of Patriot experience, draws two lessons in the Week 1 reading:

* An automated system run by a crew that has not been trained to question it is, in practice, a fully automated system.
* Patriot's engagement software descended from an earlier missile-defense program designed for an environment where nearly every radar contact would be hostile. Over Iraq, nearly every contact was friendly.

## Questions for Week 1
* Was this operator error? What would the operators have needed in order to do better?
* Was the software wrong (an implementation error), or was it doing what it was designed to do in the wrong setting (a specification error)?
* Who, if anyone, was "in control" of the decision to fire?
* What would you want to know before fielding a system like this again?

## Why we keep coming back to this case
Each unit of the course gives you a new lens. We reuse Patriot to test each one, and in Week 15 you analyze it again with all of them.

| Unit | Lens | Question it raises about Patriot |
| --- | --- | --- |
| 1. When automation fails | Specification, trust, assurance | What was the system built to do, and who vouched for it? |
| 2. The model | Error costs, confidence, shift | How does a classifier behave when the mix of targets changes? |
| 3. The data | Measurement, validity | What did "hostile" mean in the data the system saw? |
| 4. The humans | Automation bias, human control | What was the crew really able to decide in the time available? |
| 5. The system | Coupling, control structure | Which interactions between parts made this possible? |
| 6. The ecosystem | Governance, acquisition | Who decides a system is ready, and who is accountable when it is not? |

## Sources
* Hawley, J. K. (2017). [Patriot Wars: Automation and the Patriot Air and Missile Defense System](https://www.cnas.org/publications/reports/patriot-wars). Center for a New American Security.
* Brookings. [Understanding the errors introduced by military AI applications](https://www.brookings.edu/articles/understanding-the-errors-introduced-by-military-ai-applications).
* Ding, J. (2024). [Machine Failing: How Systems Acquisition and Software Development Flaws Contribute to Military Accidents](https://tnsr.org/2024/10/machine-failing-how-systems-acquisition-and-software-development-flaws-contribute-to-military-accidents/). *Texas National Security Review* 8(1).
