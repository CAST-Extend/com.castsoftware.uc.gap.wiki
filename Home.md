# 1. Introduction
The CAST Quality Model provides thousands of Quality Rules for dozens of different programming languages and architectural best-practices. The results of a normal assessment with CAST AIP for a medium-sized application typically finds tens of thousands of violations. The violations lead to the calculation of the values for each quality rule, and then to the value of aggregated KPIs.

_The cost or the effort of removing all defects for an application is almost always too high_. It happens especially in Agile ALM and in DevOps context, when it is needed provide enhancements and structural improvements to the users in a very short time. 

Therefore, AIP provides the feature of selecting specific violations and grouping them in Action Plans. An Action plan is a subset of violations selected to be removed from the application, typically in the next development cycle.

_Which are the violations that should be selected?_ It depends on the user's target. The user might choose to target as much as possible one or more business factor (Security, Robustness, Efficiency, Changeability, Transferability, … or all of them: the whole Total Quality Index), under the constraint of limited resources.

_Which are the violations that give the maximum advantage to reaching the target?_ It depends on many factors:
* There are rules with different weights (In effect in the CAST Quality model there are two levels of aggregation, so you must consider the weight of the rule for calculating the Technical Criteria to which it contributes, and then the weight of the TC for the calculation of the Business Factor)
* Rules have different normalization thresholds (the percentage of violations for each rule is normalized in a scale from 1 to 4, and the thresholds are different from rule to rule). It leads to a different behavior for each rule: there are rules where only few violations lead to the minimum value and other rules where are allowed hundreds of violations.
* There are rules marked as Critical (this is a small subset of rules considered very urgent to fix, low values for these rules cause direct lowering of one or more KPIs) which pose a cap on the KPIs.

Sometimes only critical violations can be considered, but it is not said to be valid in any situation. Each time an application is analyzed, the distribution of the violations can be completely different. This landscape depends on the behavior of developers, on the technologies used, on the type of architectural choices they have made. For instance, violations could be related to rules not marked as critical, but in such a quantity as to compromise the quality of the application.

In addition, we must consider that each violation fixing effort depends on the violated rule: interventions on the very same object to correct a naming convention problem rather than a programming practice problem may take very different timings. In some cases, it may be necessary to rewrite entire portions of code or entire procedures, but not in others. For architectural issues, it may be necessary to intervene on many different components located even in different application layers.

_Which are the objects to correct, within the selected rule?_ For violations regarding the same rule we must choose the objects that are most used; in this way, we can guarantee a wider benefit across the application while keeping the effort low.

Given the complexity of the problem and the amount of data to handle, it is very difficult for human agents to manually generate good quality action plans. Even using automated algorithms based on top-down hierarchical techniques such as decision trees, or systems based on _a priori_ rating for rules, there is a strong risk of producing a poorly optimized course of action.

To provide a good Action Plan, you must consider all these factors together, with a holistic view.
This requires an Artificial Intelligence approach, and that’s what is done by the GAP Optimizer.

# 2. How It Works
The problem of finding the best action plan for an application can be considered a search problem in a huge space. Indeed, the number of possible subsets of violations for an application with N violations is 2^N (Cardinality of Power Set). This number is huge: if you mean that a medium-sized app could have more than 10.000 violations, it means: 2^10.000 .

The space where to find the optimal action plan is a multidimensional (N dimensions) and qualitative space (each violation is identified by the rule violated and the object that violates it: they are pure qualitative data). 

If we define a “Fitness” function for each action plan, the problem of finding the best action plan can be defined as the problem of finding the global maximum of this function.


