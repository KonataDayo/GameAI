# Goal-Driven Agent Behavior
## Basic Concepts & Ideas
类似于将FSM中state的概念改为Goal，以Goal来对决策当前应当执行的行为是什么
**基本步骤**(还挺简炼的我举得)
1. Select High-level abstract goal
2. Recusively **decompose** the *big* goal into a plan of aciton that can be followed.
  - Decompose into smaller **subgoals**
  - Decomposition involves choices
3. Satisfy each smaller goals **in turn**
  - 我说的是in turn,意思是顺序很重要，我的前一步步骤完成之前不会跳转到下一个同一层级的goal（有点类似于依赖关系Dependency）

e.g. 
```txt
Buy Sword
|
|--Get Gold
|     |
|     |--Follow Path
|     |        |
|     |        |--Traverse Edge(1st)
|     |        |
|     |        |--Traverse Edge(2nd)
|     |        |
|     |        |--(...)
|     |
|     |--Pick Up Nugget
|
|--Go To Smithy
```

returning enum states after being processed
* inactive
* active: will be processed each update step
* completed
* failed: either replan or be removed

## Implementation of Goal Stack
TODO: COMPOSITION PATTERN??

## Processing Subgoals
ensure all completed/failed goals are removed from the list before processing the next subgoal
In **Composite** Goal
```cpp
template<class entity_type>
int Goal_Composite<entity_type>::ProcessSubgoals()
{
  // remove all completed/failed goals
  while(!m_SubGoals.empty() && (m_SubGoals.front()->isComplete() || m_SubGoals.front()->hasFailed()))
  {
    m_SubGoals.front()->Terminate();
    delete m_SubGoals.front();
    m_SubGoals.pop_front();
  }
  if(!m_SubGoals.empty())
  {
    int StatusOfSubGoals = m_SubGoals.front()->Process();
    if(StatusOfSubGoals == completed && m_SubGoals.size() > 1)
    {
      return active;
    }
    return StatusOfSubGoals;
  }
  else return completed;
}
```

### EXAMPLE(Atomic Goal)
1. Active
```cpp
void Goal_TraverseEdge::Active()
{
  m_Status = active;
  switch(m_Edge.GetBehaviorFlag())
  {
    case NavGraphEdge::swim:
    {
      m_pOwner->SetMaxSpeed(script->GetDouble("Bot_MaxSwimmingSpeed"));
      // set appropriate animation
      break;
    }
    case NavGraphEdge::crawl:
    {
      m_pOwner->SetMaxSpeed(script->GetDouble("Bot_MaxCrawlingSpeed"));
      // anim
      break;
    }
  }
  // record the time the bot starts this goal
  m_dStartTime = Clock->GetCurrentTime();
  m_dTimeExpected = m_pOwner->CalculateTimeToReachPosition(m_Edge.GetDestination());
  static const double MarginOfError = 2.0;
  m_dTimeExpected += MarginOfError;

  // set steering target, moving according to our steering behavior to target
  m_pOwner->GetSteering()->SetTarget(m_Edge.GetDestination());
  if(m_bLastEdgeInPath) m_pOwner->GetSteering()->ArriveOn();
  else m_pOwner->GetSteering()->SeekOn();
}
```

2. Process
主要是负责判断状态
比如是否Stuck，然后判断当前goal是否complete/failed...

3. Terminate
```cpp
void Goal_TraverseEdge::Terminate()
{
  m_pOwner->GetSteering()->SeekOff();
  m_pOwner->GetSteering()->ArriveOff();
  m_pOwner->SetMaxSpeed(script->GetDouble("Bot_MaxSpeed"));
}
```
还原状态

### EXAMPLE(Composite Goal/High-level Goal)
```cpp
void FollowPath::Activate()
{
  m_iState = active;
  // get a ref of edge(path)
  PathEdge edge = m_Path.front();
  m_Path.pop_front();
  
  switch(edge.GetBeahviorFlags())
  {
    case NavGraphEdge::normal:
    {
      AddSubGoal(new Goal_TraverseEdge(m_pOwner,edge,m_Path.empty()));
      break;
    }
    case NavGraphEdge::goes_through_door:
    {
      AddSubGoal(new Goal_NegotiateDoor(m_pOwner,edge,m_Path.empty()));
      break;
    }
    case NavGraphEdge::jump:
    {
      // add subgoal
      break;
    }
    // more cases, just add subgoals
    (...)
    default:
    {
      throw std::runtime_error("<Goal_FollowPath::Active>: Unrecognized edge type");
    }
  }
}
```

```cpp
int Goal_FollowPath::Process()
{
  ActivateIfInactive();
  m_Status = ProcessSubgoals();
  if(m_Status == completed && !m_Path.empty())
  {
    Activate();
  }
  return m_Status;
}
```

还应该支持处理事件HandleMessage(const Telegram& msg)
步骤：
1. ForwardMessageToFrontMostSubgoal(msg) 按照goal hierarchy分发事件消息
2. 如果失败 则让当前Goal来处理信息

思考：UE的消息系统和书里面这么OOP-style的共同点在哪？
* UE其实用Behavior Tree来表达，节点失败如何处理(Selector/Sequence...)，而且UE还内置了Timer/Event Dispatcher等回调函数来处理事件的
* 更进一步关于Goal System
  - UE是**树式调度＋内置结果传播**，本质就已经是一个堆栈式分层行为调度系统
  - 等价于UE中BTTask的**EBTNodeResult::InProgress**这样的东西
  - UE也有消息冒泡，但是轮不到你来处理，都是自动处理好了

循环执行的Subgoal来达成目标
```cpp
int Goal_MoveToPosition::Process()
{
  ActivateIfInactive();
  m_Status = ProcessSubgoals();
  ReactivateIfFailed();
  return m_Status;
}
```

## Goal Arbitration 目标抉择
To start with,在Goal Arbitration里面是包含很多number, data, etc.的，因为我们要通过数字来tweak，通过权重(Desirability)选择不同的行为

### Example: Think
Goal_Think: arbitrate between available strategies
6 strategies:
* Explore (Patrol)
* Get Health (Get Item) 找最近的点去吃血包
* Get Weapon (Rocket Launcher)
* Get Weapon (Shotgun)
* Get Weapon (Railgun)
* Attack Target

Every think update each of these strategies is **evaluated and given a score**(和EQS一样). The strategy with the highest score is assigned to be the one the agent will attempt to satisfy
* 每个Goal中都有**CalculateDisirability(AActor* Owner)**的方法
* 在Composite Goal中汇总一起算
```cpp
void Arbitrate()
{
  for each e in Evaluators
  (...)
}
```

#### Details Of Desirability Calculation
通常需要一个对于该目标的信息进行处理的一个scaler,一般习惯是[0,1]做一个Standardization,然后怎么去tweak desirability就自行决定、指定公式了

##### Putting It All Together
遍历找到Subgoal with the Highest Desirability

### Spin-offs
#### Personalities
由于Desirability Calculation的Diversity & Standardization，可以通过在Calculation中**乘**不同的角色特定的**系数**来改变其**Goal Arbitration Preference**，从而有不同Personality的效果

#### State Memory
Digest: The stack-like(LIFO) nature of composite goals automatically endows agents with a memory, enabling them to temporarily change behavior by pushing a new goal (or goals) onto the front of the current goal's subgoal list. As soon as the new goal is satisfied it will popped from the list and the agent will resume whatever it was doing previously.

##### EXAMPLE 1: Automatic Resuming of Interrupted Activities
其实完美适配一些突发事件
e.g.
```text
Buy(Sword)
|
|--GoTo(Smithy)
|     |
|     |--FollowPath
|             |
|             |--TraverseEdge(3rd Waypoint)
|            
|--PurchaseItem(Sword)
```
假如现在有一个突发事件，遭遇战，那么此时实际上只需要push进stack里面即可达成目的，因为LIFO的特性，要么执行这个temporary subgoal失败导致退出 要么就是succeeded然后弹出继续执行previous subgoals

```text
Buy(Sword)
|
|--GoTo(Smithy)
|     |
|     |--FollowPath
|             |
|             |--DefendAgainstAttacker
|             |
|             |--TraverseEdge(3rd Waypoint)
|            
|--PurchaseItem(Sword)
```

##### EXAMPLE2 2: Negotiating Special Path Obstacles
对于特殊的一些路径，比如搭lift，站在移动平台上通过一些不可跨越的地方
These "obstacles" should be transparent(透明指的是我们的Agent是aware of这些障碍的，是知道他们的存在，知道有方法可以通过) to the path planner since they are not barriers to an agent's movement
在NavGraph中可以用一条Edge来映射，cost有点不同就是了

EXAMPLE: 比如现在我们要穿过一扇门，那么在NavGraph中所有穿过这扇门的edge都会标注上一个*goes_through_door*的flag
```cpp
void Goal_FollowPath::Activate()
{
  const PathEdge& edge = m_Path.front();
  switch(edge.GetBehaviorFlags())
  {
    case NavGraphEdge::goes_through_door:
    {
      AddSubgoal(new Goal_NegotiateDoor(m_pOwner, edge));
      break;
    }
    (...)
  } 
}
```
然后剩下要做的就是在Goal_NegotiateDoor::Activate()中添加Subgoal Sequence来完成/处理这个特殊edge

##### EXAMPLE 3: Command Queuing
e.g. Following the waypoints, Sequence of actions
```example
// example
Command_CollectGold -> Command_BuildBarracks -> Command_AttackEnemies
```

###### Using the Queue to Script Behaviors
enables you to script **linear** action sequences



