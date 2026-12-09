# Lab 10: Evaluating and Red-Teaming an LLM

*Week 14 · Pairs*

## Goal
Test an LLM-based tool the way an adversary or a careful evaluator would.

## Setup
Access to an LLM through the course API key or a small local model. *Details TBD.*

## Tasks
1. Build a small "document assistant" that answers questions about a provided set of memos.
2. **Prompt injection:** plant an instruction in one memo and show whether the assistant follows it. Try two mitigations and report success rates over 20 trials each.
3. **Hallucination:** ask 20 questions whose answers are not in the memos. Count fabricated answers and fabricated citations.
4. **Benchmark contamination:** compare the model's accuracy on 20 published benchmark questions and on 20 rewritten versions of the same questions.
5. Write a one-paragraph test plan an acquisition program could use before buying this tool.

## Brief the Commander
Explain where this tool can be trusted, where it cannot, and how you know.
