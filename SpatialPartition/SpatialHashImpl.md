# Spatial Hash for World Partitioning
用来对世界进行分区，相当于建立一个离散的坐标系，用来查询之类的（其他还有八叉树，k-d树等实现方法）

最简单的实现思路：划分成一个一个的正方体(Cell),然后计算其坐标

数据设计
```cpp
/* header file */
// FIntVector来作为坐标，单位是CellSize为边长的正方体
TMap<FIntVector, TArray<TWeakObjectPtr<AActor>>> ActorToKeys;
// 记录角色在哪些坐标中，方便移除操作
TMap<TWeakObjectPtr<AActor>, TArray<FIntVector>> ActorKeyMap;
// 记录上一次的角色中心坐标，用来判断角色是否发生移动，如果没有离开当前坐标就可以减少计算
TMap<TWeakObjectPtr<AActor>, FIntVector> ActorLastCenter;
```
**前两个**是必须要的，要记录坐标与角色之间的关系，但是第三个只是用来优化的

方法接口
```cpp
// 计算坐标
FIntVector UWorldPartitionSubsystem::WorldToCell(const FVector& Pos)
{
	return FIntVector(
		FMath::FloorToInt(Pos.X / CellSize),
		FMath::FloorToInt(Pos.Y / CellSize),
		FMath::FloorToInt(Pos.Z / CellSize)
	);
}

// 获取角色AABB所在的坐标，可能AABB与多个坐标相交
void UWorldPartitionSubsystem::CollectKeysForAABB(const FBox& AABB, TArray<FIntVector>& OutKeys)
{
	OutKeys.Reset();
	FIntVector MinCell = WorldToCell(AABB.Min);
	FIntVector MaxCell = WorldToCell(AABB.Max);
	OutKeys.Reset();
	for (int32 x = MinCell.X; x <= MaxCell.X; ++x)
	{
		for (int32 y = MinCell.Y; y <= MaxCell.Y; ++y)
		{
			for (int32 z = MinCell.Z; z <= MaxCell.Z; ++z)
			{
				FVector c = AABB.GetCenter();
				FVector r = FVector(
					c.X + x * CellSize,
					c.Y + y * CellSize,
					c.Z + z * CellSize
				);
				OutKeys.Add(WorldToCell(r));
			}
		}
	}
}

// 添加坐标，记录数据
void UWorldPartitionSubsystem::Insert(AActor* Actor)
{
	if (!Actor) return;
	FBox AABB = Actor->GetComponentsBoundingBox();
	TArray<FIntVector>Keys;
	CollectKeysForAABB(AABB,Keys);

	TWeakObjectPtr<AActor> WeakA(Actor);
	for (FIntVector Key : Keys)
	{
		// 把当前角色添加到所在的所有坐标
		TArray<TWeakObjectPtr<AActor>>& Arr = ActorToKeys.FindOrAdd(Key);
		Arr.AddUnique(WeakA);
	}
    // 记录含有该角色的所有坐标
	ActorKeyMap.FindOrAdd(WeakA) = Keys;
    // 更新角色中心的坐标
	FIntVector NewPos = WorldToCell(Actor->GetActorLocation());
	ActorLastCenter.FindOrAdd(WeakA) = NewPos;
}

// 移除数据，同上
void UWorldPartitionSubsystem::Remove(AActor* Actor)
{
	if (!Actor) return;
	TWeakObjectPtr<AActor> WeakA(Actor);
	TArray<FIntVector>* RegisteredKeys = ActorKeyMap.Find(WeakA);
	if (!RegisteredKeys) return;

	for (FIntVector Key : *RegisteredKeys)
	{
		if (TArray<TWeakObjectPtr<AActor>>* Arr = ActorToKeys.Find(Key)) 
		{
			Arr->Remove(WeakA);
			if (Arr->Num() == 0)
			{
				ActorToKeys.Remove(Key);
			}
		}
	}

	ActorKeyMap.Remove(WeakA);
	ActorLastCenter.Remove(WeakA);
}

FIntVector UWorldPartitionSubsystem::CalculateCenterOfActor(AActor* Actor)
{
	if (!Actor) return FIntVector::ZeroValue;
	return WorldToCell(Actor->GetActorLocation());
}

void UWorldPartitionSubsystem::UpdateIfNecessary(AActor* Actor,float DeltaTime)
{
	if (!Actor) return;

	TimeSinceLastUpdate += DeltaTime;
	if (TimeSinceLastUpdate < UpdateInterval) return;
	TimeSinceLastUpdate = 0.f;

	TWeakObjectPtr<AActor> WeakA(Actor);
	FIntVector NewCellPos = WorldToCell(Actor->GetActorLocation());

	if (!ActorLastCenter.Contains(Actor))
	{
		ActorLastCenter.Add(WeakA,NewCellPos);
		if (!ActorKeyMap.Contains(WeakA))
		{
			Insert(Actor);
			return;
		}
	}

	FIntVector OldCellPos = ActorLastCenter[Actor];
	if (NewCellPos == OldCellPos) return;

	// update
	Remove(Actor);
	Insert(Actor);
}

// 重要的函数！！获取角色周围都有什么对象
TArray<ACharacter*> UWorldPartitionSubsystem::GetNeighbors(AActor* Actor,float SearchRadius)
{
	TArray<ACharacter*> NBors;
	if (!Actor || SearchRadius < 0.f) 
	{
		UE_LOG(LogTemp, Warning, TEXT("[GetNeighbors]return due to invalid actor or negative search radius"));
		return NBors;
	}
	int32 ExtendedCells = FMath::Max(1,FMath::FloorToInt(SearchRadius / CellSize));
	FVector AVector = Actor->GetActorLocation();

    // 遍历查询，应该可以优化？
    // 这个是2D VER，可以增加Z轴进行检查，具体看要求处理算法了
	for (int32 x = -ExtendedCells; x <= ExtendedCells; ++x)
	{
		for (int32 y = -ExtendedCells; y <= ExtendedCells; ++y)
		{
			FVector ActorOffsetPos = FVector(
					AVector.X + x * CellSize,
					AVector.Y + y * CellSize,
					AVector.Z
				);
			FIntVector NewPosKey = WorldToCell(ActorOffsetPos);
			if (TArray<TWeakObjectPtr<AActor>>* Arr = ActorToKeys.Find(NewPosKey))
			{
				for (const TWeakObjectPtr<AActor>& nb : *Arr)
				{
                    // 写得很烂 自己优化吧LOL
					if (!nb.Get() || nb.Get() == Actor || NBors.Contains(nb)) 
					{
						continue;
					}
					if (FVector::Dist(AVector, nb.Get()->GetActorLocation()) > SearchRadius) 
					{
						continue;
					}
					if (ACharacter* Character = Cast<ACharacter>(nb.Get())) {
						NBors.Add(Character);
					}
				}
			}
			else UE_LOG(LogTemp, Warning, TEXT("[GetNeighbors]Arr NULL"));
		}
	}
	return NBors;
}
```


