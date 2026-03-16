# Practical Path Planning
First of all: **绘制NavigateGraph**(or say **NavMesh**)

以下讨论一些常见的scenario
## Tile/Cell Based
found abundantly in RTS/war game genres
Tile type: Square/Hex
occasionally have **a cost maneuvering** a game unit

### Points of Visibility(POV)
connecting all the important areas in the world geometry

#### Expanded Geometry
Automatically generates the POV graph structure for the new maps to be of any use
* Expanding the polygons by an amount proportional to the bounding radius of the **game agents**
* Then an algorithm is run to test for line of sight between vertices, and edges are added to the graph appropriately

#### NavMesh
NavMesh的生成是更偏好于**凸多边形(Convex Polygon)**的，因为其**凸多边形内任意两点连线都是在图形内部**的性质（可以不用细分路径或者检测障碍）
* Coarseness MATTER!!!
  - 如果颗粒度太大（太粗糙），有些很容易被看到的地方可能会无法到达，e.g. 一个90度墙角

##### Solution: Finely Grained Graphs
Introducing **Flood Fill Algorithm**

###### Stack-Based recursive implementation
Four-way flood fill(ofc you can make it eight-way)
Flood-fill (node):
 1. If node is not Inside return.
 2. Set the node
 3. Perform Flood-fill one step to the south of node.
 4. Perform Flood-fill one step to the north of node
 5. Perform Flood-fill one step to the west of node
 6. Perform Flood-fill one step to the east of node
 7. Return.

Disadvantages
- Uses a lot of memory, particularly when using a stack.
- Tests most filled pixels a total of four times.
- Not suitable for pattern filling, as it requires pixel test results to change.
- Access pattern is not cache-friendly, for the queuing variant.
- Cannot easily optimize for multi-pixel words or bitplanes.

###### Span Filling
pseudo-code
```text
fn fill(x, y):
    if not Inside(x, y) then return
    let s = new empty stack or queue
    Add (x, y) to s
    while s is not empty:
        Remove an (x, y) from s
        let lx = x
        while Inside(lx - 1, y):
            Set(lx - 1, y)
            lx = lx - 1
        while Inside(x, y):
            Set(x, y)
            x = x + 1
      scan(lx, x - 1, y + 1, s)
      scan(lx, x - 1, y - 1, s)

fn scan(lx, rx, y, s):
    let span_added = false
    for x in lx .. rx:
        if not Inside(x, y):
            span_added = false
        else if not span_added:
            Add (x, y) to s
            span_added = true
```

##### Adding Items That Agents Can Pick Up & Use
* Idea: These items can be added **as nodes** to the navigation graph
* Designing Thoughts: Items such as ammunition & armor can be put directly in the most commonly used paths of the game agents, because they have more important objectives

##### Using Spatial Partitioning to Speed Up Proximity Queries

### Path Planner Class
Minimal Functionalities
* plan a path from current position to any other positions
* planning the **least cost path** between current position to items' positions

Path Planning Steps
1. Find the closest **visible unobstructed** graph node to the bot's current location
2. Find the closest visible unobstructed graph node to the **target location**
3. Use a search algorithm
```cpp
bool PathPlanner::CreatePathToPosition(Vector2D TargetPos,list<Vector2D>&path)
{
  m_vDestinationPos = TargetPos;

  // 检测当前位置与目标位置是否有被阻碍，需要传入Owner的AABB半径/BoxExtend来计算是否被阻挡
  // 如果没有阻挡就直接可以使用Arrive(Steering Behavior)前往目的地
  if(Owner->GetWorld()->isPathObstructed(Owner->GetActorLocation(),TargetPos,Owner->AABBRadius()))
  {
    path.push_back(TargetPos);
    return true;
  }

  int ClosestNodeToBot = GetClosestNodeToPosition(Owner->GetActorLocation());
  // 一般只有设计得不好或者卡在墙/障碍物里面了才会
  if (ClosestNodeToBot == no_closest_node_found) return false;
  
  int ClosestNodeToTarget = GetClosestNodeToPosition(TargetPos);
  // 更常见，比如玩家操纵的时候点击墙体
  if (ClosestNodeToTarget == no_closest_node_found) return false;

  // 创建算法类来搜索路径
  AStar search(m_NavGraph,ClosestNodeToBot,ClosestNodeToTarget);
  list<int> PathOfNodeIndices = search.GetPathToTarget();

  if(!PathOfNodeIndices.empty())
  {
    // copy 
    ConvertIndicesToVector(PathOfNodeIndices,path);
    path.push_back(TargetPos);
    return true;
  }
  return false;
}
```

#### Balance Choosing Algorithm
* A*更适合对**已知的/单一的**目标点进行最短路径查询
  - 如果有多个相似物品/目标位置的话，A*是没什么好办法处理的，只有遍历每个点，一个一个的计算查询，但显然很慢
  - 但对于RTS/RPG这些来说，有很多类似物品/目标位置的情况不在少数，如Warcraft金矿，树木之类的

对A*的一些概念理解澄清
| 名称 | 存储内容 | 作用 |
| -- | -- | -- |
| G | 从起点到当前节点的**实际代价** | 决定路径是否最短（最优性） |
| H(Heuristic) | 从当前节点到终点的预估代价（猜测） | 引导搜索**方向** |  
| F | G + H(总预估代价) | 决定节点在优先级队列中的优先级 |

对于最小距离数组(minDist)的维护还是要用G(edge的实际边长)，用于进行松弛操作，保证路径的最优性
(松弛这些和Dijkstra's还是一样的)
i. G是离**当前起始节点**最近
ii. F = G + H是离**终点节点**最近最优的方向优先级

* Dijkstra's则更适合如果有**许多类似**的物品的时候进行最短路径查询
  - Dijkstra's是生成一颗最短路径树，要么**找到指定目标点**时候停止，要么**已经完整生成整棵树**才停止
  - 其*贪心*带来的性质，无论是哪种停止的情况都是有利的（无论如何都只需要跑一次算法的计算流程）

算法的终止条件: 判断当前点是否和目标点是用一个Node

### Representing Graph in Nodes OR Edges
Scenario 1 需要明确在哪一段要以什么行为方式移动，e.g. swim, tiptoe, crawl
* Edges better,因为edge就是一段路程，便于获取信息与切换
  - Edge的方法还可以进行其他处理，比如标注为一个临时的木桥，如果桥塌了不可通过，这些事件的处理方便不少，或者是桥塌了要游泳过去，这条路径的cost变大了要进行修改也方便
* Node的话只在一个node上标注信息还不够，还要在结束的node上标注更多的信息

```cpp
class NavGraphEdge : public GraphEdge
{
public:
  enum BehaviorType
  {
    normal = 1 << 0,
    tippy_toe = 1 << 1,
    swim = 1 << 2,
    crawl = 1 << 3,
    creep = 1 << 4
  };
protected:
  BehaviorType m_iBehavior;
};
```

#### Modifying the Path Planner Class to Accomodate Annotated Edges
```cpp
bool PathPlanner::CreatePathToPosition(Vector2D TargetPos, list<PathEdge>& path)
{
  if(Owner->GetWorld()->isPathObstructed(Owner->GetActorLocation(),TargetPos,Owner->AABBRadius))
  {
    path.push_back(PathEdge(Owner->GetActorLocation(),TargetPos,NavGraphEdge::normal));
    return true;
  }

  int ClosestNodeToBot = GetClosestNodeToPosition(Owner->GetActorLocation());
  if (ClosestNodeToBot == no_closest_node_found) return false; // no path

  int ClosestNodeToTarget = GetClosestNodeToPosition(TargetPos);
  if (ClosestNodeToTarget == no_closest_node_found) return false;

  AStar search(m_NavGraph,ClosestNodeToBot,ClosestNodeToTarget);
  // AStar Pathfinding
  path = search.GetPathAsPathEdges();

  if(!path.empty())
  {
    // 
    // add Starting Location
    path.push_front(PathEdge(Owner->GetActorLocation(),path.front().GetSource(),NavGraphEdge::normal));
    // add Target Location
    path.push_back(PathEdge(Owner->GetActorLocation(),TargetPos,NavGraphEdge::normal));
    return true;
  }
  return false;
}
```

### Path Smoothing
如果是按照grid或者string pulling之类的话，一般path都是比较硬，比较直的，看起来不自然，因为真人不会莫名奇妙之字形走路(zigzag)

* Simple One: A*,Manhattan Distance Heuristic, **penalizes** each change in **direction**(把方向转变也放到启发计算中)
* Rough But Quick: **Check the Passibility** between adjacent edges
  - 如果相邻的两条路径直接没有障碍，可以直接穿过，就优化
    1. Grab the **source** position of E1
    2. Grab the **destination** of E2
    3. 检查这两点间是否连通可达（主要是障碍物问题）
  * Precise but slow
    - e1每前进一次都要完整遍历一次

  ## Methods for Reducing CPU Overhead

### Precalculated Paths
* Game Environment is **static**
* Have memory to spare

## Makes It Lively
有时候要计算的路径数量多了或者其他计算多，可能计算出来路径会有点延迟，但我希望我操作玩家的时候没有延迟，点击移动位置就立刻开始移动（此时路径还没被计算出来），怎么处理？
* 移动到玩家指定的位置（已知位置）
  - **seek** towards the goal until it receives notification from the search path manager
  - 先直接seek一段时间，毕竟都是大致朝向移动位置的（只不过不保证是最优路径，但看起来向该位置移动的效果是真的）
* 移动的物品（只知道物品类型，但不知道具体位置）
  - **wander** until it receives notification

### Problems
当我们执行上述做法的时候（尤其是seek），当路径被计算出来并且通知的时候，我们可能已经移动了相当一段距离
如果此时还继续按照原来计算的路径来走可能会导致要往回走，这就不好了

* Solution
All the excess waypoints are automatically deleted
* Inspiration
Time-sliced path planning therefore should alwats be used in conjunction with some sort of path smoothing

* STEPS
  1. 定位当前在旧路径上的进度（progress）：把当前位置**投影**到当前路径的折线（polyline），得到一个“在路径上的最近点/进度值”。
    ps.垂线
  2. 删除路径上“已过/在身后”的点：删除那些位于进度之前的 waypoints（或把起点替换为当前位置的投影点）。
  3. 可达性检测（visibility / raycast）：从当前位置沿新路径向前**找第一个可直接到达**（直线无碰撞 / 在navmesh内）的点，剪掉前面不可达的点。
    ps.其实也是某种程度上的smoothing了
  4. 拼接 + 平滑（stitch + smooth）：把当前位置当作新的起点，把新路径拼上去，然后运行 smoothing（funnel、shortcut、elastic band 等）生成最终走线。
  5. 容忍 & 阈值：如果当前位置离新路径起点太远（超过阈值），直接单独重新seek到目标或立即使用新路径（避免无限拼接/抖动）。

## Hierarchical Pathfinding
**superimposed NavGraphs** of different granularities, coarse or fine...
* Coarse-> High-level: connectivity of areas
* Fine-> Low-level: detailed NavMesh in a specific area

### Sticky Situations
Q: Agent Getting Stuck
被堵住了，然后又被推开了，此时如果继续对下一个waypoint进行seek的话可能会一直卡墙/撞墙

Solutions
1. **calculate** the distance to its current waypoint
  - if remains the same distance, our agent if **either stuck or being pushed away by separation force**
2. Calculate thr **expected arrival time** 
  - if current time exceeds the expected one, **REPLAN** the route
  - **MarginOfError** should  =be **small** enough to prevent agents looking dumb
```cpp
Edge next = GetNextEdgeFromPath();
ExpectedTimeToReachPos = next.Cost / Bot.MaxSpeed;
MarginOfError = 2.0f;
ExpectedTimeOfReachPos += MarginOfError;
```
