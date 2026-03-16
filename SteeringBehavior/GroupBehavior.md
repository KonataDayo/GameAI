# Group Behavior
**Steering Behaviors** that take into consideration some or all of the other vehicles in the game world
考虑范围：以vehicle为中心的一个圆，半径称为*neighborhood radius*

## Flocking
**Reference: Boids Model by Craig Reynolds**

![alt text](../../../PICS/10c74f712c04bacb3606af7e42157189.jpg)
* Tips:说明了是Group Behavior就一般是对一个群体用，比如Separate就是让周围的对象都散开

### Separate
```cpp
Vector2D SteeringBehaviors::Separation(const std::vector<Vehicle*>& neighbors)
{
    Vector2D SteeringForce;
    for(int i = 0;i<neighbors.size();i++)
    {
        if(neighbors[i] != MyVehicle && neighbors[a]->IsTagged())
        {
            vector2D ToAgent = MyVehicle->GetActorLocation() - neighbors[a]->GetActorLocation();
            // 与周围对象到自身的距离成反比(inversely proportional)
            SteeringForce += Vec2DNormalize(ToAgent) / ToAgent.Length();
        }
    }
    return SteeringForce;
}
```
### Alignment
让周围的都与自身的朝向(Rotation)一致（如图）
一般做法实际上是求**平均朝向**
```cpp
int NeighborCount = 0;
Vector2D AvgHeading;
for(auto n : neighbors)
{
    AvgHeading += n->GetHeaidng();
    NeighborCount++;
}
if(NeighborCount > 0)
{
    // 具体API做法自行变通
    AvgHeading /= (double)NeighborCount;
    AvgHeading -= MyVehicle->GetHeading();
}
return AvgHeading;
```
Q: 为什么求平均朝向而不是一个一个计算
A: 1.复杂度较低，比较稳定，简单 2.更平滑，微调直至与群体方向对齐

### Cohesion
towards the **center of mass of its neighbors**
```cpp
int NeighborCount;
Vector2D CenterOfMass;
for(auto n : neighbors)
{
    CenterOfMass += n->GetActorLocation();
    NeighborCount++;
}
if(NeighborCount > 0)
{
    CenterOfMass /= (double)NeighborCount;
    Steering Force = Seek(CenterOfMass);
}
return SteeringForce;
```

### 对Flocking的一些思考
Q1: 为什么都是用平均的数值？
A : 我们希望Flocking的行为能对在自己的**单独一个的对象上调用**，而不是传入周围一个范围的对象然后对所有对象作用，所以算平均实际上是**随波逐流**，跟随周围环境/其他对象的趋势，从而平滑地实现目的

## Combining Steering Behaviors
将SteeringBehavior抽离成一个Interface/Class，让对象持有并且开启某一行为，效果进行**叠加**，从而对象变得智能
>ps.正如上面的思考所说，这些行为都是可以直接对单一对象施加的
>>所以只要开启功能就会自动叠加效果
>>>也不太用考虑传入什么参数去探测之类的
```cpp
Vehicle* Sheep = new Vehicle
Sheep->Steering()->SeparationOn();
Sheep->Steering()->AlignmentOn();
Sheep->Steering()->CohesionOn();
Sheep->Steering()->ObstacleAvoidanceOn();
Sheep->Steering()->WanderOn();
(...)
```
随后只需要统一处理计算即可
```cpp
// 还要注意应该控制在最大SteeringForce范围之内
SteeringForce = Sheep->Steering()->Calculate();
// should be truncated to make sure its magnitude never exceeds the limit
```

### Weighted Truncated Sum
最简单的思路：乘自身权重计算
Drawbacks:每一帧都在计算(costly)，并且很难权衡合适的比重，再之，如果有反向的作用力，权重就可能导致一些诡异，你不希望看到的行为

#### Weighted Truncated Running Sum With Prioritization
stretch a great balance between **speed** and **accuracy**

**Proiritization**: Process important behaviors first
**Sum**: Iterate through every active behavior and summing up the forces
Sum由bool AccumulateForce()来完成，*没有剩余的力的时候返回false*，有剩余的力继续加即可
```cpp
// General idea
FVector2D SteeringBehaviors::Calculate()
{
    m_SteeringForce = FVector2D::ZeroVector;
    FVector2D force;
    if(On(wall_avoidance))
    {
        // 躲开墙壁，不撞墙是第一要务，后面乘上权重
        force = WallAvoidance(MyVehicle->GetWorld()->Walls) * m_MultWallAvoidance;
        if(!AccumulateForce(m_SteeringForce,force)) return m_SteeringForce;
    }
    (...)
    /* 后续其他行为类比即可 */
    return m_SteeringForce;
}

bool SteeringBehaviors::AccumulateForce(FVector2D RunningTotal, FVector2D ForceToAdd)
{
    // calculate how much steering force the vehicle has used so far
    float MagnitudeSoFar = RunningTotal.Length();
    
    float MagnitudeRemaining = MyVehicle->MaxForce() - MagnitudeSoFar;
    if (MagnitudeRemaining <= 0.f) return false;

    float MagnitudeToAdd = ForceToAdd.Length();
    if (MagnitudeToAdd < MagnitudeRemaining)
    {
        RunningTotal += ForceToAdd;
    }
    else
    {
        // 无法完整加的时候就尽可能的加，实际上这样就已经把Magnitude填满，下一次调用AccumulateForce的时候就直接返回false不添加了，可以理解为剩余的力实际上影响比较小一点，没有这么重要，所以为什么说Prioritization顺序重要
        RunningTotal += ForceToAdd.Normalize() * MagnitudeRemaining;
    }
    return true;
}
```

### Prioritized Dithering(带优先级的抖动)
idea: 根据预设的概率，按priority计算行为的steering force，如果为0则不继续计算，如果不为零则继续
```cpp
FVector2D SteeringBahviors::CalculateDithered()
{
    // reset
    m_SteeringForce = FVector2D::Zero;

    // the behavior propabilities
    const float prWallAvoidance = 0.9f;
    const float prObstacleAvoidance = 0.9f;
    const float prSeparation = 0.8f
    (...)

    // calculate wall avoidance
    if (On(wall_avoidance) && RandFloat() > prWallAvoidance)
    {
        m_SteeringForce = WallAvoidance(MyVehicle->World()->Walls()) * WeightWallAvoidance / prWallAvoidance;
    }
    if (!m_SteeringForce.IsZero())
    {
        m_SteeringForce.truncate(MyVehicle->MaxForce());
        return m_SteeringForce;
    }

    //calculate ObstacleAvoidance
    if (On(wall_avoidance) && RandFloat() > prObstacleAvoidnace)
    {
        (...)
    }
    if (!m_SteeringForce)
    {
        m_SteeringForce.truncate(MyVehicle->MaxForce());
        return m_SteeringForce;
    }

    // other behaviors
    (...)
}
```
* far less CPU time, but at the cost of accuracy and also need to tweak propailities

Suitable Scenarios
* low on resources
* agent's movements are precise

## Ensuring Zero Overlap
prevent vehicles overlap one another (ps. Separation Force is NOT enough)
idea: **non-penetration constraint**
```cpp
template<class T, class conT>
void EnforceNonPenetrationConstraint(const T& entity, const conT& ContainerOfEntities)
{
    for (typename conT::const_iterator curEntity = ContainerOfEntities.begin(); curEntity != ContainerOfEntities.end(); ++curEntity)
    {
        if (*curEntity == entity) continue;
        FVector2D ToEntity = entity->GetActorLocation() - (*curEntity)->GetActorLocation();
        float DistFromEachOther = ToEntity.Length();
        // 如果两者距离小于两者的半径和，就应该反向直接施加力
        float AmountOfOverlap = (*curEntity)->Radius() + entity->Radius() - DistFromEachOther;
        if (AmountOfOverlap >= 0)
        {
            // 直接移动
            entity->SetActorLocation(entity->GetActorLocation() + (ToEntity/DistFromRachOther) * AmountOfOverlap);
        }
    }// next entity
}

// 外层循环
for (auto& Agent : AllAgents) // 循环n次
{
    EnforceNonPenetrationConstriant(Agent, AllAgents); // 循环n-1次
}
```
### 一些想法
实际上Runtime: O(n^2),n agents, (n-1) neighbors，时间开销还是相当厉害的，大群体的时候可能不太合适（虽然Spatial Partitioning也能进行一定的优化，变为O(n*k)）
还有一个问题就是直接移动(直接使用SetActorLocation这样的方法)，实际上也就是和RVO的差距，直接移动实际上不考虑当前邻居，不平滑

## Spatial Partitioning
Agent数量多起来的时候，再像之前那样每次for loop里面清空然后Tag、检查Tag就变得不太现实了
How? -> **by Partitioning the world space** e.g. BSP trees, quad-tree, oct-trees

### Cell-space Partitioning
* 2D space is divided into a number of cells, each cell contains a list of pointers to all entities it contains.
* Updated whenever an entity changes position

进行Partitioning之后，我们的检测对象就只剩下区内的对象了，无需遍历所有对象（开销太离谱了，之前就想吐槽）

- STEP1 An entity's bounding radius is approximated with a **box**
- STEP2 The cells that **intersect** with this box are tested to see if they contain any entities(找到Box和周围相交的cell，然后看看这些cells里面是否含有Vehicle)
- STEP3 All the entities contained within the cells from step2 are examined to see if they are positioned within the neighborhood radius. If they are, they are added to the neighborhood list
>在Box内，在相邻的cell中，但是还要在**自身检测的半径中**
![alt text](../../../PICS/dd67ac96613462f377f330a5a50d8d9a.jpg)
>> 3D场景中其实类似，只不过Box变成立体，圆变成Sphere

If entities maintain a minimum separation distance from each other, then the number of entities each cell can contain is **finite**
这就导致Runtime直接和cell内的对象数量直接线性相关了O(n*k)...(much better than O(n^2))
```cpp
template<class entity>
void CellSpacePartition<entity>::CalculateNeighbors(FVector2D TargetPos, float QueryRadius)
{
    std::list<entity>::iterator curNBor = m_Neighbors.begin();
    
    // create query box
    InvertedAABBox2D QueryBox(TargetPos - FVector2D(QueryRadius, QueryRadius), TargetPos + FVector2D(QueryRadius, QueryRadius));

    // iterate through each cell and test
    std::vector<Cell<entity>>::iterator curCell;
    for (curCell = m_Cells.begin(); curCell!=m_Cells.end(); ++curCell)
    {
        // test if overlaps
        if (curCell->pBBox->isOverlappedWith(QueryBox) && !curCell->Members.empty())
        {
            std::list<entity>::iterator it = curCell->Members.begin();
            // add neighbors into the list created
            for (it; it!=curCell->Members.end(); ++it)
            {
                *curNBor = *it;
                curNBor++;
            }
        }
    }// next cell
    // mark the end of the list with a zero
    *curNBor = 0;
}
```
#### 一些思考
实际上我倒是觉得遍历所有的cell没什么必要，你传入了TargetPos,那就可以将这个坐标转换为cell index然后利用radius计算出应该检查的周围的cell，只检查这些cell即可，开销会小不少

## Smoothing
Occasion: 两个行为的临界情况，比如在太小的距离内有威胁要远离敌人，刚离开范围威胁解除又有其他行为往回走，循环往复
A simple alternative by Robin Green of Sony: **Decouple the heading from the velocity and to average its value over several update steps**

### Smooth常见方式
this vector records the average of a vehicle's heading vector and is updated each simulation step
* 向量平均
```cpp
TArray<FVector> RecentForces;
int MaxHistory = 5;
// 对最近n帧取均值
FVector Smooth(const FVector& newForce) {
    RecentForces.Add(newForce);
    if (RecentForces.Num() > MaxHistory)
        RecentForces.RemoveAt(0);
    FVector sum = FVector::ZeroVector;
    for (auto& f : RecentForces) sum += f;
    return sum / RecentForces.Num();
}
```

* 指数平滑
只存一个历史向量
```cpp
SmoothedForce = FMath::Lerp(SmoothedForce, CurrentForce, Alpha);
```



