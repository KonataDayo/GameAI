# Steering Behavior
## Seek
![Seek](https://cdn.tutsplus.com/gamedev/authors/legacy/Fernando%20Bevilacqua/2012/10/08/steering_forces_seek_path.png)
```text
steering = truncate (steering, max_force)
steering = steering / mass
velocity = truncate (velocity + steering , max_speed)
position = position + velocity
```

## Flee
The flee behavior uses those same two forces, but they are adjusted to make the character **run away** from the target:
![Flee](https://cdn.tutsplus.com/cdn-cgi/image/width=400/gamedev/authors/legacy/Fernando%20Bevilacqua/2012/10/15/steering_forces_flee_path.png)

## Arrival
When it reaches the destination the steering force keeps acting on it based on the same rules, making the character "bounce" back and forth around the target.
缓慢停下有一个过程，而不希望它一下子速度变为0，The gradual slow down process is calculated based on the radius of the slowing area and the distance between the character and the target
![Arrival](https://cdn.tutsplus.com/cdn-cgi/image/width=400/gamedev/authors/legacy/Fernando%20Bevilacqua/2012/10/15/steering_forces_arrival_velocities.png)
```cpp
// Calculate the desired velocity 
desired_velocity = target - position
distance = length(desired_velocity)
// Check the distance to detect whether the character 
// is inside the slowing area 
if (distance < slowingRadius)
{
    // Inside the slowing area 
    desired_velocity = normalize(desired_velocity) * max_velocity * (distance / slowingRadius)
}
else
{
    // Outside the slowing area. 
    desired_velocity = normalize(desired_velocity) * max_velocity
}
// Set the steering based on this 
steering = desired_velocity - velocity
```

## Wandering

### Searching for enemy
索敌的时候可以融入Steering Behavior来移动，防止AI离玩家太远
```csharp

// Calculate the wander force 
private function wander() :Vector3D {
   var now :Number = (new Date()).getTime();
   if (now >= nextDecision) {
	// Choose a random position for "target" 
   }
   // return a steering force that pushes the character 
   // towards the target (the seek behavior) 
   return seek(target);
}
// 融入SteeringBehavior
public function update() :void {
   steering = wander()
   steering = truncate (steering, max_force)
   steering = steering / mass
   velocity = truncate (velocity + steering , max_speed)
   position = position + velocity
}
```

### Wander Implementation
![Wandering](https://cdn.tutsplus.com/cdn-cgi/image/width=400/gamedev/authors/legacy/Fernando%20Bevilacqua/2012/10/30/wander_displacement_force.png)
![WanderForce](https://cdn.tutsplus.com/cdn-cgi/image/width=500/gamedev/authors/legacy/Fernando%20Bevilacqua/2012/10/30/wander_displacement_add_circle_center.png)
The basic idea is to produce **small random displacements** and apply to the character's current direction vector (the velocity, in our case) every game frame.
但注意到图中圆心在角色前方，为了更真实，应该将圆心放在**期望运动方向**上
Tips：3D的时候可以优化为半球体（AI朝向角色的前半球体）

## Pursuit
### Predicting the future
![Predict](https://cdn.tutsplus.com/cdn-cgi/image/width=400/gamedev/authors/legacy/Fernando%20Bevilacqua/2012/11/30/pursuit_avoid_route.png)
```cpp
position = position + velocity * T
```
认为target直线运动，对接下来的T帧运动近似，T大小要合适，太大太小都起不到"Predict"的效果
### Pursuing
The pursuit behavior works pretty much the same way seek does, the only difference is that the pursuer will not seek the target itself, but its position in the near future.
![Pursuing](https://cdn.tutsplus.com/cdn-cgi/image/width=400/gamedev/authors/legacy/Fernando%20Bevilacqua/2012/11/30/pursuit_boid_vectors.png)
```csharp
public function pursuit(t :Boid) :Vector3D {
  T :int  = 3;
  futurePosition :Vector3D = t.position + t.velocity * T;
  return seek(futurePosition);
}
public function update() :void {
  steering = pursuit(target)
  steering = truncate (steering, max_force)
  steering = steering / mass
  velocity = truncate (velocity + steering , max_speed)
  position = position + velocity
}
```

## Evade
![Evade](https://cdn.tutsplus.com/cdn-cgi/image/width=800/gamedev/authors/legacy/Fernando%20Bevilacqua/2012/11/30/pursuit_boid_vectors_evade.png)
利用反向向量，然后用距离作为scale控制向量大小（evade的权重）

## Collision Avoidance/Obstacle Avoidance
只关注正前方最靠近的，阻碍路线的
```cpp
ahead = position + normalize(velocity) * MAX_SEE_AHEAD
```
SOLUTION 1：One possible solution to check for collision is the line-sphere intersection - the line is the ahead vector and the sphere is the obstacle. 
估算的提前量的前端与障碍之间的距离与障碍半径的比较
![CollisionAhead](https://cdn.tutsplus.com/cdn-cgi/image/width=1200/gamedev/uploads/2013/05/avoidance_ahead_check_inside.png)
SOLUTION 2：将障碍的半径扩大角色CollisionBoxWidth * 0.5（一半），然后检测是否与角色方向延长线有交点
![alt text](../../../PICS/b90850430d2829c5d4f61609b514cc10.jpg)

```cpp
avoidance_force = ahead - obstacle_center
avoidance_force = normalize(avoidance_force) *  
```
![AvoidanceRoute](https://cdn.tutsplus.com/cdn-cgi/image/width=1200/gamedev/uploads/2013/05/avoidance_calculare_force.png)
然后这个Avoidance的SteeringForce直接添加到当前作用的SteeringForce中即可
问题：（1）太近的时候或者已经在碰撞范围内，the character will touch (or enter) the obstacle, skipping the avoidance process because no collision was detected
->新增一个PlayerPosition的位置Vector来检测
（2）靠太近的时候，细微操作可能就会导致ahead向量有COLIISION,比如单纯转变个方向
->Solution:作为scaler的dynamic_length设置为0或者大一点点

### Calculating Steering Force
用**局部坐标系(Local Coordination)**计算力后应用到全局坐标系
分为两个方向的力
* Lateral Force侧向力
in proportion to the **vehicle's distance tfrom the obstacle**
* Braking Force制动/刹车力（运动反方向）


## Wall Avoidance
角色前方不同角度的几个方向有feeler（类似老鼠的胡须用来探测一样）检测与墙体是否有碰撞
![](../../../PICS/b5a38cc83882a62d870acff956c98f3f.jpg)
根据与Wall的Penetration Depth来计算SteeringForce实现Wall Avoidance

## Interpose拦截
应用场景：断传球，保镖挡子弹etc.
找两个agent之间连线的**中点**，提前量估计用的Δt就大概估测就可以了
* Δt的估计方式：用当前位置到中点所需要的时间作为Δt（其实可以列个方程更加精确地求）
```cpp
// quick coding
FVector2D MidPoint = (AgentA->GetActorLocation() + AgentB->GetActorLocation()) * 0.5f;
float TimeToReachMidPoint = FVector2D::Dist(MyVehicle->GetActorLocation(),MidPoint) / MyVehicle->GetMaxSpeed();
FVector2D APos = AgentA->GetActorLocation() + AgentA->GetVelocity() * TimeToReachMidPoint;
FVector2D BPos = AgentB->GetActorLocation() + AgentB->GetVelocity() * TimeToReachMidPoint;
MidPoint = (APos + BPos) * 0.5f;
return Arrive(MidPoint,fast);
```


## Hide
多用途，可以用于找掩体，躲开角色之类的
STEP1: 遍历障碍物，决定一个掩体
* 掩体的计算方法一般是：角色到障碍物后侧，（简单方法）而后侧具体位置是角色当前位置与障碍物中心连线的延长线上，具体位置由用户决定
STEP2: 用Arrive去到最近的障碍物后，如果附近无法找到障碍物，那么Evade
### 一些改进
* 可以改为在n秒内如果看到对象就进行Hide
* 如何Hide到pursuer的背后/看不见的地方？使用点乘处理结果
* 在定义的“威胁范围”内才进行Hide

## Path Following
Applications:
* **patrol** important areas
* **traverse** difficult terrain
* **navigate**
* must visit a series of checkpoints

### Implmentation
* 最简单实现：checkpoint做成链表，然后用seek到达当前设置目标checkpoint，然后获取下一个checkpoint以此重复

## Offset Pursuit(保持一定位移的追逐)
Applications:
 - 体育游戏盯住对手角色
 - 太空飞船对接
 - 跟踪飞机
 - 形成战斗队形
Implementation: Arrive(WorldOffsetPos + leader->GetVelocity() * LookAheadTime);

