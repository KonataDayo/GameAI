# Transition Problems
Problem: Static Prioritization
1. 我们通过各种flags/tags去按priority依次检查是否激活node
2. Only way to transitioning from higher to lower priorities is by **aborting** or **completing** current behavior, which means we'll be writing a lot **if-else** things 

* BT are directed **ACYCLIC** graphs
  * **BUT** high level AI decision making is usually **cyclic** & **contextual**
  * 我们可以用一个非环形(Acyclic)结构表达BT,但是不意味着我们应该这么做

但回到BT DEFN
* Defn. A **behavior tree** is a mathematical model of **plan execution**
BT可以进行一些恰当的决策decisions，比如我在dodge的时候应该躲左边还是右边etc.但我们**不应该做的是改变当前整个dodge的goal**
* Requires a **coarse** granularity of actions in BT
* Idea: Execution-oriented
  * Ask: "I've made a decision, what are the steps I need to execute it"

# State Machine/BT Hybrid
FYI:
* State Machines: excellent for describing **states & transitions**
  * Bad for defining *sequence of actions*
* Behavior Trees: excellent for describing **sequence of actions**
  * Allow *parallel execution* of actions
  * Bad for defining *transitions & reactions*
* BTs are NOT an ideal technique for AI decision making


