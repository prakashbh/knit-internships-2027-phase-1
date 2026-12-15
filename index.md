---
layout: default
title: Ten Problems, Ten Interns
description: Internship 2027
---

# Ten Problems, Ten Interns: Internship 2027

We are offering ten open problems on how intelligent systems are designed and built. One person will be selected for each problem and will work on it for five months, with step-by-step guidance along the way.

**Anyone interested can apply.** If you are in your 8th semester, you can also take this as your officially approved 8th semester internship.

**The application deadline has been extended to 30 December 2026.**

| | |
|---|---|
| **Who can apply** | Anyone interested, including 8th semester students |
| **Duration** | 5 months from your start date |
| **Start date** | Third or fourth week of January 2027 |
| **Openings** | 10 (one person per problem) |
| **8th semester students** | Can take it as an internship officially approved by the college |
| **Stipend** | Not guaranteed; possible for exceptional work, at the end |
| **Apply by** | 30 December 2026 |

---

## Why this internship

Most people today meet AI only at the surface. They try a tool, write a prompt, connect an API and move on to the next release. That is enough to use AI, but it won't tell you why a system works, where it will fail or how to build a better one.

This internship is meant to deepen your thinking by taking you to the core of the subject, in three ways:

- **The philosophy.** Each problem begins with a question people still disagree on, such as what intelligence is, what is worth remembering, or who should decide. You will learn to take a position and defend it.
- **The architecture.** You will look beneath the tools at how these systems are put together, and why they were designed that way.
- **The foundations.** You will work through the core ideas by reading about them and building them yourself. Tools will keep changing, and strong foundations will help you make sense of whatever comes next.

---

## Guidelines

Please read these before you choose a problem.

1. **Apply only if you want to learn.** This is not an internship where you turn up and collect a certificate. Most of its value is in the five months of work, so apply if that work is what interests you.
2. **Expect several kinds of work.** Every project involves reading papers, research, design, coding and writing. You will do all of them, whichever problem you choose.
3. **Choose the problem, not just the title.** Each one starts from a question that has no single correct answer. Pick the question you would be happy to think about for five months.
4. **You will be guided.** The work is broken into steps, and you will be told what to work on at each stage. The thinking and the building are yours.
5. **You will finish with something complete.** By the end, you will have built a full bundle around your problem: learning material, code, design, documentation, a working product and a research paper.

---

## The ten problems

| No. | Topic | The question |
|---|---|---|
| 1 | [Engineering Intelligence](#problem-1-engineering-intelligence) | What separates intelligence from automation? Can intelligence emerge from a collection of simple rules? |
| 2 | [Inside the Transformer](#problem-2-inside-the-transformer) | How does a system decide what deserves attention and what can be ignored? |
| 3 | [The Architecture of Thinking](#problem-3-the-architecture-of-thinking) | Should intelligence emerge from one powerful system or a collection of specialized systems working together? |
| 4 | [Engineering Recommendations](#problem-4-engineering-recommendations) | Should a system recommend what we already like or help us discover what we might like? |
| 5 | [Memory, Context and Knowledge](#problem-5-memory-context-and-knowledge) | What should a system remember, what should it forget, and when should it seek new knowledge? |
| 6 | [Software Engineering in the AI Era](#problem-6-software-engineering-in-the-ai-era) | How do we design systems when the behaviour of their individual components is no longer entirely predictable? |
| 7 | [The Architecture of AI Agents](#problem-7-the-architecture-of-ai-agents) | When should a system follow instructions, make independent decisions or seek assistance? |
| 8 | [Engineering Decisions Under Uncertainty](#problem-8-engineering-decisions-under-uncertainty) | When should a system explore new possibilities, and when should it exploit what it already knows? |
| 9 | [Designing Human-AI Collaboration](#problem-9-designing-human-ai-collaboration) | How should intelligence, responsibility and decision-making be distributed between humans and machines? |
| 10 | [Architecting Intelligence at Scale](#problem-10-architecting-intelligence-at-scale) | Is a larger and more complex system necessarily more intelligent? When does simplicity become an advantage? |

### Problem 1: Engineering Intelligence

*What separates intelligence from automation? Can intelligence emerge from a collection of simple rules?*

**The problem.** A thermostat reacts to its surroundings, a chess engine beats grandmasters, and a flock of birds moves as one with no leader. Which of these would you call intelligent, and why? This project looks for a defensible line between a system that carries out rules and one that does something its rules never spelled out.

**What you will explore.** Rule-based and expert systems, cellular automata, swarm behaviour, and the shift from hand-written rules to learned ones. You will build small systems from simple rules and study what appears when those rules interact.

**The thinking you will develop.** Turning a vague word like "intelligence" into something you can define, test and argue about, and recognising when complex behaviour has a simple cause.

### Problem 2: Inside the Transformer

*How does a system decide what deserves attention and what can be ignored?*

**The problem.** Read a long sentence and you instinctively know which words matter to each other. A transformer has to calculate this, for every token and at every layer. This project opens up the architecture behind modern language models to see how that calculation works and what it costs.

**What you will explore.** Tokens and embeddings, queries, keys and values, multi-head attention, positional information, and why attention becomes expensive as the input grows. You will build the core pieces yourself and visualise what they attend to.

**The thinking you will develop.** Understanding a system from the inside instead of only calling it through a library, and connecting the mathematics on paper to behaviour you can observe.

### Problem 3: The Architecture of Thinking

*Should intelligence emerge from one powerful system or a collection of specialized systems working together?*

**The problem.** You can hand every task to one large model, or divide the work among smaller specialists. The single model is simpler to run. The specialists may be cheaper or more accurate, but someone has to route the work, combine the answers and settle disagreements. This project asks when each design is the better one.

**What you will explore.** Monolithic and modular designs, mixture-of-experts models, ensembles, routing, and multi-agent systems. You will build both kinds of solution for the same task and compare their quality, cost and failures.

**The thinking you will develop.** Breaking a problem into parts, judging whether the split was worth the coordination it created, and defending an architecture with evidence.

### Problem 4: Engineering Recommendations

*Should a system recommend what we already like or help us discover what we might like?*

**The problem.** A system that recommends only what you already enjoy is usually safe, and eventually dull. One that keeps surprising you may lose your trust. Every recommender sits somewhere between the two, and its position shapes what people watch, read and buy.

**What you will explore.** Content-based and collaborative filtering, the cold-start problem, feedback loops, and ways to measure diversity and novelty alongside accuracy. You will build a recommender in which the balance between familiar and new can be adjusted and studied.

**The thinking you will develop.** Questioning what a metric really rewards, and seeing how a design choice in the system affects the people who use it.

### Problem 5: Memory, Context and Knowledge

*What should a system remember, what should it forget, and when should it seek new knowledge?*

**The problem.** A system that remembers nothing has to start again every time. One that keeps everything becomes slow, costly and cluttered with facts that are no longer true. A useful system must decide what to keep, what to drop, and when its own knowledge is not enough.

**What you will explore.** Context windows, short-term and long-term memory, embeddings and vector search, retrieval-augmented generation, and strategies for summarising, updating and expiring information. You will build an assistant with a memory that you designed.

**The thinking you will develop.** Treating information as something with a cost and a lifespan, and designing systems that can tell when they do not know.

### Problem 6: Software Engineering in the AI Era

*How do we design systems when the behaviour of their individual components is no longer entirely predictable?*

**The problem.** Traditional software engineering relies on a simple promise: the same input gives the same output. Put an AI model inside the system and that promise weakens. The answer may vary, or be wrong while sounding confident. The system around it still has to be reliable.

**What you will explore.** Testing and evaluating non-deterministic components, validation and guardrails, fallbacks, monitoring, and which familiar engineering practices still hold. You will build an application around an AI component and make it dependable.

**The thinking you will develop.** Designing for failure from the start, and reasoning about reliability as a matter of probability and not only pass or fail.

### Problem 7: The Architecture of AI Agents

*When should a system follow instructions, make independent decisions or seek assistance?*

**The problem.** An agent that asks about everything is no help, and one that never asks can do real damage. Between them lies a design problem: how much freedom should an agent have, and how does it recognise the limits of that freedom?

**What you will explore.** Planning, tool use, the loop of acting and observing, memory, permissions, and how agents recover from mistakes. You will build an agent that completes multi-step tasks and has clear rules for when to act, when to stop and when to ask.

**The thinking you will develop.** Weighing autonomy against risk, and defining boundaries precisely enough for a machine to follow them.

### Problem 8: Engineering Decisions Under Uncertainty

*When should a system explore new possibilities, and when should it exploit what it already knows?*

**The problem.** Do you go back to the restaurant you like or try the new one across the road? Returning is safe, but you may never find something better. Systems that choose treatments to test, advertisements to show or moves to play face the same dilemma, often thousands of times over.

**What you will explore.** Multi-armed bandits, strategies such as epsilon-greedy, upper confidence bound and Thompson sampling, regret, and the basics of reinforcement learning. You will simulate uncertain environments and compare how different strategies perform in them.

**The thinking you will develop.** Making sound decisions with incomplete information, and judging a decision by the reasoning behind it and not by its outcome alone.

### Problem 9: Designing Human-AI Collaboration

*How should intelligence, responsibility and decision-making be distributed between humans and machines?*

**The problem.** When a person and an AI system decide together, people can trust the machine too much, or ignore it when it is right. And if the decision turns out badly, who is responsible? This project treats the partnership itself as the thing to be designed.

**What you will explore.** Human-in-the-loop systems, over-reliance and under-reliance, explanations, ways of communicating confidence, and accountability. You will design and prototype a tool in which a person and an AI share a task, then study how well the sharing works.

**The thinking you will develop.** Seeing a system from its user's side, and deciding which judgements should stay with a person and why.

### Problem 10: Architecting Intelligence at Scale

*Is a larger and more complex system necessarily more intelligent? When does simplicity become an advantage?*

**The problem.** Larger models have often performed better, but size brings cost, delay and energy use, and makes a system harder to understand. For many tasks, a small model or a plain algorithm may be enough. This project looks for the point where adding more stops being worth it.

**What you will explore.** Scaling laws, small models, distillation, quantisation, strong simple baselines, and the cost of running a system at scale. You will compare solutions of different sizes on the same task and map where the gains flatten out.

**The thinking you will develop.** Asking "compared with what?" before accepting complexity, and making engineering choices that weigh quality against cost.

---

## How to apply

1. Read the guidelines and all ten problems.
2. Choose the problem you want to work on.
3. Submit your resume, naming the problem you have chosen, by **30 December 2026**.

**[Apply here](https://www.knitarena.net/internships)**

Questions? Write to [eff.knit@gmail.com](mailto:eff.knit@gmail.com).

---

## After you apply

### Selection

- We will go through the resumes received for each problem.
- **Only one person will be selected for each problem**, so there are at most ten places.
- Selection will depend on the number of resumes received and the problems applicants choose.

### Schedule

- You can start in the third or fourth week of January 2027.
- The internship runs for five months from the day you start.
- The timeline is the same for everyone, whether or not you are taking it as an 8th semester internship.

### What you will deliver

Your work will come together as one bundle on your problem:

- **Learning material** that explains the topic to someone new to it
- **Code** for what you build
- **Design** of the system and the decisions behind it
- **Documentation** that lets others understand and use your work
- **A product** that works and can be shown
- **A research paper** on what you studied and found

### About the research paper

Your paper will be published in our own research report. It will not be submitted to an outside journal or conference, and this is not a paid publication.

### Stipend

**A stipend is not guaranteed, so please do not apply expecting one.** Interns whose work is exceptionally good may receive a small stipend at the end of the internship. The number depends entirely on the quality of the work: it may be one or two interns, it may be five, or it may be none.

### Placement

Strong work may go further than the internship, for example into a short course or a new idea worth pursuing. In such cases it could lead to a placement opportunity. This is a possibility and not a promise.

---

If one of these questions has stayed with you while reading this page, that is probably the one to apply for.

**[Apply here](https://www.knitarena.net/internships)** by 30 December 2026.
