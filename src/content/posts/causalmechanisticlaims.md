---
title: "What kind of claim are you making?"
date: "2026-12-03"
description: "Description, cause or explanation: the kind of claim decides the method."
author: "Carlos Gorostiza"
tags:
  - "econometrics"
  - "causal inference"
---

# What Kind of Claim Are You Making?

College graduates earn more than non-graduates. Now try to say _why_. Do degrees raise wages, or do higher-earning people simply go to college? And if degrees do raise wages, is it because school makes you more productive, or because a diploma tells employers you already were?

These are three different claims, and no single study can settle all of them.

Every research project starts with a claim you want to test. But the method that settles one kind of claim can be useless for another. A survey won't tell you anything about what causes what, and even a perfect experiment can't tell you _how_ something works if you don't propose a mechanism (explanation) for it.[^1] Therefore, before picking any method, figure out which kind of claim you're making:

- **Descriptive**: what is the case?
- **Causal**: does X change Y?
- **Mechanistic**: _how_ does X change Y?

Think of them as rungs on a ladder: each one presupposes the one below. You can't estimate a causal effect on something you can't measure, and you can't explain an effect you haven't established.

## In short

| Claim type                     | Example                                                                                    | What it needs                                                                        |
| ------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| **Descriptive**                | “38.6% of American adults aged 25 and older hold a bachelor’s degree or higher”            | Good measurement and a large and representative sample                               |
| **Causal**                     | “A higher minimum wage _causes_ an increase in unemployment”                               | Random assignment, or a quasi-experiment that mimics it                              |
| **Mechanistic or explanatory** | “Colonialism impoverished the conquered countries through the institutions it left behind” | Evidence on the proposed pathway, ideally from interventions on the mechanism itself |

## Descriptive claims

This is the simplest kind of claim. It states a statistical fact about a population.

The difficulty here is purely technical. You need _good measurement_ and a _large, representative sample_.

## Causal claims

Setting aside epistemological debates, we say that X causes Y if changing X, while holding all else constant, changes Y. A degree _causes_ higher wages if getting one raises your wage, all else being equal.

The catch is "all else being equal", the _ceteris paribus_ assumption. People who get degrees differ from those who don't in ability, family background and ambition. **Causal inference methods** isolate X's effect from these **confounders**.

The key idea is **counterfactuals**: what would have happened to the same person, or the same economy, without the treatment? We never see both worlds, so every method is a way of estimating the one we're missing.

Two main frameworks exist; use whichever suits your research:

- **Potential Outcomes (Rubin Causal Model):** an effect is the difference between the outcome with and without the treatment.
- **Directed Acyclic Graphs (DAGs):** draw your causal assumptions to see which variables you must control for and which you must not. DAGs also help with mechanistic claims: you can draw the mediator explicitly.

The designs, roughly from strongest to weakest:

- **Randomized Controlled Trials:** randomize who gets treated. When you can intervene, this is king.
- **Natural experiments:** a policy change or lottery does the randomizing for you.
- **Instrumental Variables (IV)** and **Mendelian Randomization:** find a variable that affects the outcome _only_ through the exposure, which sidesteps unmeasured confounders.
- **Regression Discontinuity (RDD)** and **Difference-in-Differences (DiD):** compare units just above and below a cutoff, or compare changes over time between treated and untreated groups.
- **Matching (including Propensity Scores)** and **regression adjustment:** balance the covariates you _observe_. This is the weakest option, because it can't touch the confounders you didn't measure.

## Mechanistic claims

Causal inference methods usually treat the system as a black box: they tell you _whether_ and _how much_, not _how_. It is your job to think creatively, come up with novel explanations, and open that black box. A mechanistic claim names the components and interactions that carry a change in X through to a change in Y.[^2]

It sits one rung higher on the inference ladder: every mechanistic claim presupposes a causal one. If degrees don't raise wages, asking how they do is meaningless.

Back to the degree example. There are two candidate mechanisms:

- Human capital: school makes you more productive.
- Signaling: a diploma tells employers you were already productive.

Both predict that graduates earn more, which is why wage data alone can't separate them. To test a mechanism, you need evidence on the pathway itself, ideally by intervening on it:

- **Mediation analysis** (often run with **SEM** and defined formally with **NPSEMs**) splits the total effect into a direct part and a part that flows through the mediator. It needs strong assumptions about confounding between the mediator and the outcome.
- **Experiments on the mediator** manipulate the mechanism directly. If blocking it removes the effect, the mechanism matters.
- **Process tracing** checks, step by step, whether each link in the hypothesized chain shows up in a case.
- **Differential equations** and **grey-box models** write the mechanism as explicit rules and test their predictions.
- **Triangulation** combines methods with different biases. If they agree, the mechanism is more credible.

For signaling specifically, look for predictions that signaling makes and human capital doesn't:

- **Audit studies:** send out identical fake resumes, with and without a degree. Skills are held constant on paper, so any gap is the signal.
- **Sheepskin effects:** if wages jump in the diploma year by more than one year of learning justifies, the paper is doing the work.
- **Employer learning:** if the degree is only a signal, its premium should fade as employers observe real productivity.

None of these is clean. Audit studies measure callbacks, not wages, and people who finish the final year differ from those who drop out. These are the usual problems with observational data. That's why social scientists lean on natural experiments and econometric designs, for mechanistic claims as much as for causal ones.

### Name your claim, then pick the tool

Most methodological mistakes come from a mismatch between the claim and the tool. Before you open your statistical software, write your hypothesis in one sentence and ask which rung it sits on:

- **Does it say what _is_?** Then it's descriptive. Check your measurement and your sample.
- **Does it say what _changes_ what?** Then it's causal. Find your counterfactual.
- **Does it say _how_?** Then it's mechanistic. Establish the effect first, then look for a prediction that only your mechanism makes.

For mechanistic claims, remember that no experiment will hand you the mechanism. You have to conjecture an explanation first, then try to refute it through the methods above.[^1] That's how you do science.

[^1]: Deutsch, D. (2011). _The beginning of infinity_. <https://www.amazon.com/dp/0143121359/>

[^2]: Craver, C. (2025, January 6). _Mechanistic explanation_. Open Encyclopedia of Cognitive Science. <https://oecs.mit.edu/pub/vgigt1aq/>
