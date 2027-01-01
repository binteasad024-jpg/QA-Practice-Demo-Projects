# Requirements review: Kettle & Co. 2.0

## The situation
The product team has sent you the attached draft PRD, `kettle-2.0-spec-DRAFT.md`. Development is due to start on Monday. You are the only QA person on the project, and the product owner wants to know: **is this spec ready to build and test?**

You are reviewing the document, not testing software. No code exists yet. Your job is to find problems while they are cheap to fix.

## What to look for
Read every requirement with these questions in mind:
- **Ambiguous:** could two people read it differently? (vague words, undefined terms)
- **Contradictory:** does it conflict with another requirement, in the same section or elsewhere?
- **Missing:** what happens in the case the spec doesn't mention? (errors, limits, edge cases, who can do what)
- **Untestable:** how would you prove it passed or failed?
- **Risky:** security, money, legal, or data-integrity concerns
- **Dependent:** does it rely on existing behaviour or data you already know about from earlier tasks (the version 1 shop, the database)?

## Deliverables

**Part A: Findings log (spreadsheet).** One row per issue: ID, requirement reference (e.g. R-3.2), category, description of the problem, why it matters to the business or the customer, the question you'd ask, and your suggested fix or wording.

**Part B: Question list for the product owner.** Your 20 most important questions, grouped by feature and labelled Blocking (can't build or test without an answer), Important, or Nice to know.

**Part C: Risk-based test approach.** Choose the 5 riskiest areas of the spec and justify the choice. For each, give 5 concrete test ideas (including negative and boundary cases), so 25 in total.

**Part D: One-page summary for the product owner.** A testability rating from 1 to 5 for each section (2 to 9), your overall recommendation (ready, ready with conditions, or not ready), and the 3 things that must be resolved before development starts.

**Stretch (optional):** a state diagram of an order's life (placed, cancelled, shipped, delivered, returned, refunded) showing where the spec leaves transitions undefined.

## Timeline and rules
| When | What |
|------|------|
| **Checkpoint: 90 minutes after you start** | Send me your 10 most important findings so far, ranked, one line of reasoning each. |
| **Final deadline: end of the same working day** | Parts A to D submitted. |
| **Next morning: 15-minute review** | You present your top findings. I will challenge them and ask "so what?" on several. |

- **You may ask me up to 3 questions**, as if I were the product owner. Choose them carefully; I'll only answer what the spec should have answered.
- Work alone. You may use the version 1 requirements, the Kettle & Co. site, and your database knowledge from the earlier tasks.
- Quality beats volume. Fifteen sharp, well-argued findings are better than 60 shallow ones.

## How you'll be assessed
- Did you find the issues that could cost the business money, trust, or legal trouble, and not only wording nitpicks?
- Did you connect requirements to each other and to what you already know about the system?
- Are your questions specific and answerable?
- Does your risk selection show judgement?
- Can you defend a finding under challenge?
