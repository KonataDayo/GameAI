# Utility
**Decision making** forms the core of any AI system

General Concept: Every possible action is **scored** at once and one of **the top scoring action** is chosen
(但注意在*数值上*应该是要有一个统一的量纲，这样才能统一计算，变得**可比较**)
* on the same scale across the entire system, usually using **normalized scores**

Utility means **how much we desire something**. This can change based on **personality** or **context of the situation**

## Principle of Maximum Expected Utility
* What's good about Utility: Game worlds are usually nondeterministic, it's hard to kn ow if an action will be preferable  if you can't determine the results of performing that action.

* Expected Utility:
$$
EU = \sum_{i=1}^{n} D_i P_i
$$
multiply the utility score by the probability of each possible outcome and sum up these weighted scores

## Decision Factors
我们可以创建多个衡量标准/指标(namely Decision Factors),然后将这些factors以不同的形式组合起来，比如某几个ExpandDesire = Average(Crowdedness, FoodStorage, Housing)，Average甚至可以是一个加权算术，这样一来，我们的关注点就是factors了，然后我们就可以通过组合来创建不同utility
