# Navigation Mesh & Pathfinding

One of the advantages of using a navigation mesh is that an agent can **go anywhere** in a cell as long as it is convex because it is essentially the definition of convex. It also means that the agent is **not limited to a specific waypoint network**, so if the destination is out of the waypoint network, it can go directly to it instead of going to the nearest point in the network. A navigation mesh can also be used by many types of agents of different sizes, **rather than having many waypoint networks for agents of different sizes.** 

Using a navigation mesh also **speeds up** graph exploration because, technically, a navigation mesh has fewer nodes than an equivalent waypoint network (that is, a network that has enough points to cover a navigation mesh). 

A navigation mesh contains convex polygonal nodes (called cells). Each cell can be connected to each other using connections defined by an edge shared between them (or portal edge).

In a navigation mesh, each cell can contain **information about itself**. For example, a cell may be labeled as toxic, and therefore only those units capable of resisting this toxicity can move across it.

## Navigation Meshes In practice

A navigation mesh implementation is actually three algorithms :
1. A graph navigation algorithm
2. A string pulling algorithm
3. And a steering/path-smoothing algorithm 

把起点和终点投影到cell上，然后吸附（snap），只需要吸附到cell的边上就可以了，只是防止点在cell外部对寻路计算造成影响，然后我们就有起始cell和目标cell
```java
Vector3f lineToPoint = pointToProject.subtract(start);
Vector3f line = end.subtract(start);
Vector3f returnedVector3f = new Vector3f().interpolateLocal(start, end, lineToPoint.dot(line) / line.dot(line));
```

### STEP1: Graph Search Algorithm

In a 3D game, it is common to represent a navigation mesh graph as a graph of flat polygons that **aren't orthogonal to each other.**

**USE AStar**
* We begin the algorithm by traversing through the connections each of the neighboring cells of the current cell until we arrive at the end cell, doing a sort of exploration / filling. 

使用的对象是cells，把cells(也就是我们切分出来的convex polygons)当作结点，用AStar就是找从起始cell到目标cell的最短路径

* While continuing to explore, we also keep a reference of the **connection** used to move from the current cell to its neighbor. This will be useful later. 
  - 这个Connection就是portal,也就是两个polygons的重合边，从Polygon A到Polygon B经过的边就是portal
  - 保存是用来后续使用Funnel Algorithm和重建路径来计算

### STEP2: String Pulling Algorithm
Now that we have a queue of cells that describes an optimal path, we have to find a queue of points that an AI agent can travel to. This is where the string pulling is needed. 

**use Funnel Algorithm**
* The funnel is composed of 3 points: a central apex, a left point (called left apex) and a right point (called right apex). At the beginning, the tested point is on the right side, then we alternate to the left and so on until we reach our point of destination. (as if we were walking) 
* When a point is in the funnel, we continue the algorithm with the other side. 
* If the point is **outside the funnel**, depending on which side the tested point belongs to, we **take the apex from the other side of the funnel and add it to a list of final waypoints**. 
* ps. 在使用String Pulling Algorithm之前要记得把起始和目标处的portal(connection)边添加到数据结构中

reference/tutorial: https://www.bilibili.com/video/BV1PtwreXERv/?spm_id_from=333.337.search-card.all.click&vd_source=fcee46a5fb98ebada6c8c0d7bf928a3e


### STEP3: The Steering Algorithm
Steering Behavior Document

## Summary
what people called "Navmesh" was actually a collage of algorithms rather than a single monolithic one. 



## Convex Polygon Node Graphs
Node: Convex Polygons
Edge: **Portal**


