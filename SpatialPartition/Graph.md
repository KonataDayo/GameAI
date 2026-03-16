# Graphs In Game AI
## Categories
### Navigate Graphs
extremely handy for helping your game agents decide how to get from A to B
* ps. A game agent is NOT restricted to moving along the graph edges , it can move to any unobstructed position within the game environment

#### Cell-based Maps
* mostly in RTS/RPG games

Node: **Center Point** of the cell
Weight/Cost: related to the **terrain** of the cell

Drawbacks:
* costly to search
* Taking up large amount of memory

### Dependency Graphs
**Resource Management**
to describe the dependencies between buildings, materials, units, and technologies available to a player
USAGE:
* decide on strategies
* predict the future status of an opponent
* assign resources effectively

### State Graphs
for FSM, showing transitions bewteen states

## Graph Search Algorithms
### Uniformed Graph Searches aka. Blind Searches
不考虑边长权重cost
USAGE:
* Completely explore a graph
* pathfinding (exist or not)

#### DFS
#### BFS
#### Dijkstra's Algorithm
(Vector/Array)minDist: 当前结点到起点结点的最小距离
(Vector/Array)Visited: 

### 游戏引擎的处理方法
绘制NavMesh(切分成多个德劳内三角形)，然后用Funnel Algorithm来优化路径
