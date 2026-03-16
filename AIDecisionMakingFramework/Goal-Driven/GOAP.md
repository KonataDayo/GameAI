# Goal-Oriented Action Planner

## World State
- World Sate
  - collection of variables
    - Used to communicate desire
      - e.g. Use Node X, be attacking character Y
  - Desired world-state for each potential plan(要满足条件才可以执行goal)
  - AI has a current world-state
  - Often, only care about a few at a time
- Building a plan
  - Find a valid goal
  - Fina an action that satisfies the goal
  - Find an action that satisfies the previous action
  - Repeat until current world-state is matched
  - Use A* to path-find from goal's desired world-state to current world-state(用这些信息来构建一个graph)
    - Path distance is a set cost per action
    - Heuristic is the number of world-states that still need to be satisfied

## In-Game
### Performance
- Minimize number of world-state variables
  - Planning costs scale with variable count
  - Most of the boolean states were folded into one enumeration
- keep plan length short
  - Move logic out of the planner into other systems, the planner does not need to do everything(SRP让组件责任更加内聚单一)
  - Let other specialized systems take some of the burdun

#### Systems
* Planner Driving Systems
  * sensors, target selection, awareness(alert, suspicious, ambient, etc.)
  * 与Goal list的联动配合
    * 可以根据awareness level来配置不同的actions（类似MAP）
* High-Level Systems
  * Example: Investigation System
    * AI register interest
    * Role is assigned to AI
      * Lead Investigator
      * Watch Investigator's back
      * Dismiss immediately
    * Planner executes the assigned role (Much easier to expand our system!!)
      * **STRATEGY** in design pattern
      * the exact logic of the assigned role is in another system, we just need to call that function
* Conclusion
  * Move stand-alone logic out of the planner
  * Reduce CPU load of your AI
  * improving behaviors becomes easier
  * 实际上就是SRP，暴露更少信息/接口给Planner，解耦 just like we did in design pattern