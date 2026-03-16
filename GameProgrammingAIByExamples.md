# FSM
## Benefits
* easy to debug
* low overhead
所谓的思考只有：if-this-then-that(branching)
* Intuitive
interaction between progammers and designers

## RULES
Basic unit：Block/State
**turning BEHAVIORS into STATES**
Tick/Update -> **switching states**, updating member data etc.

Q: How to declare a **state**?
A: A **CLASS**

### Common Interfaces
(by Inheritence, polymorphism)
e.g. Enter(); Exec(); Exit();
* ps. UE有点不一样，但思路是类似的

One OPTION: each state is a **SINGLETON** object, optimization for memory
* Drawback: 多个对象使用同一个状态的时候，对于一些数据存储无法处理，比如ActorLocation

### Reusability
use template class
declaraton be like
```cpp
class MyState : public State<AMyActor>
{
	// ...
}
```
denoting which Actor the state is affilated to

EXAMPLE: 比如The Sim里面去厕所的状态打断前一个状态，
### Global State
**无论当前处于哪个状态，都要持续执行的逻辑**
对于通用的State可以声明为Global

*EXAMPLE1.* SIM4 去厕所是一个所有角色都有的，为提高复用性干脆直接声明为Global
*EXAMPLE2.* 敌人AI一直要进行视线检测，无论是处于巡逻状态还是追击状态

### State Blip
处理上述情况对先前State的打断，退出"去厕所"State的时候应该回复到**先前状态**
use a member obj/ptr to store

## Notification
or say Delegate in UE, actually **OBSERVER MODE**
CORE CONCEPT: **Event-Driven**

Consists of:
* msg struct
* Event/Message Dispatcher

### Distributing messages
* Receiver
* msg struct
* Event(for **Broadcast**)
UE API: FOnEventHappens OnEventHappens
(return value can be a boolean or some enum types to denote whether the message has been sent successfully or not)

### Handlers/Callback Functions

# Autonomously Moving Game Agents

Definition: An autonomous agent is a system situated within and a part of an emvironment that **senses that environment and acts on it**, over time, in pursuit of its own agenda and soa as to effect what it senses in the future

