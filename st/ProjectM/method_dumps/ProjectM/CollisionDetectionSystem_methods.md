Type: CollisionDetectionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.CollisionDetectionSystem
	ProjectM.CollisionDetection GetCollisionDetectionAsync(Unity.Jobs.JobHandle& dependency)
		  = dependency.
		il2cppMethodInfo. = 
		  = dependency.
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.CollisionDetectionSystem
	ProjectM.CollisionDetection GetCollisionDetectionAndComplete()

		this.Complete()
		this. = constant1
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.CollisionDetectionSystem
	System.Void AddInputJobHandle(Unity.Jobs.JobHandle jobHandle)
		Unity.Jobs.JobHandle _InputJobHandle = this._InputJobHandle

		[instruction error - managed method being called is null]
		this._InputJobHandle = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CollisionDetectionSystem
	System.Void OnCreate()
		ulong local1 = 0
		System.Int32 4 = 4

		..ctor(0x1000, 4) //(Int32 capacity, Allocator allocator)
		this._EntityMap = local1
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.DynamicCollision>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Aggroable>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Door>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AiPointOfInterest>()
		local4[3] = componentType4
		entityQueryDesc.Any = local4
		Unity.Entities.ComponentType[] local9 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local9[0] = componentType5
		entityQueryDesc.All = local9
		Unity.Entities.EntityQueryDesc[] local11 = new Unity.Entities.EntityQueryDesc[1]

		if (local11 != 0)
		    local11[0] = entityQueryDesc

		    [instruction error - managed method being called is null]
		    this._Query = constant45
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CollisionDetectionSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CollisionDetectionSystem
	System.Void OnUpdate()
		ulong local1 = 0
		ulong local4 = 0

		.Complete()
		ulong local6 = 0
		this._InputJobHandle = local6
		this._InputJobHandle.version = local6

		System.Int32 int32 = .CalculateEntityCount()

		System.Int32 capacity = .Capacity

		if (int32 > capacity)

		    System.Int32 capacity2 = .Capacity

		    .Dispose()
		    ulong local11 = 0
		     += Dispose
		    System.Int32 4 = 4

		    ..ctor()
		    this._EntityMap = local11

		    System.String string = .ToString()

		    System.Int32 capacity3 = .Capacity

		    System.String string2 = .ToString()

		    System.String string3 = System.String.Concat("Resized CollisionDetectionSystem._EntityMap from ", string, " to ", string2) //(String str0, String str1, String str2, String str3)

		    UnityEngine.Debug.LogWarning(string3) //(Object message)

		    System.Int32 int322 = .CalculateEntityCount()

		    System.Int32 capacity4 = .Capacity
		endif
        
		Unity.Collections.NativeMultiHashMap`2<Unity.Mathematics.int2,ProjectM.DetectedEntity> _EntityMap = this._EntityMap

		MultiHashMapClearAsyncJob`2<Unity.Mathematics.int2,ProjectM.DetectedEntity> clearAsyncJob = NativeMultiHashMapExtensions.GetClearAsyncJob<Unity.Mathematics.int2, ProjectM.DetectedEntity>()

		Unity.Jobs.JobHandle dependency = .Dependency

		Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobExtensions.Schedule<MultiHashMapClearAsyncJob`2<Unity.Mathematics.int2,ProjectM.DetectedEntity>>()

		base.set_Dependency()

		Unity.Collections.NativeMultiHashMap`2/ParallelWriter<TKey,TValue> parallelWriter = .AsParallelWriter()

		Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Translation> componentTypeHandle = .GetComponentTypeHandle<Unity.Transforms.Translation>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.CollisionRadius> componentTypeHandle2 = .GetComponentTypeHandle<ProjectM.CollisionRadius>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Team> componentTypeHandle3 = .GetComponentTypeHandle<ProjectM.Team>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.FactionReference> componentTypeHandle4 = .GetComponentTypeHandle<ProjectM.FactionReference>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Aggroable> componentTypeHandle5 = .GetComponentTypeHandle<ProjectM.Aggroable>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Dead> componentTypeHandle6 = .GetComponentTypeHandle<ProjectM.Dead>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.AiPointOfInterest> componentTypeHandle7 = .GetComponentTypeHandle<ProjectM.AiPointOfInterest>()

		Unity.Entities.EntityTypeHandle entityTypeHandle = base.GetEntityTypeHandle()
		Unity.Entities.EntityQuery _Query = this._Query

		Unity.Jobs.JobHandle dependency2 = .Dependency

		Unity.Jobs.JobHandle jobHandle2 = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.CollisionDetectionSystem/AddEntity>()

		base.set_Dependency()

		Unity.Jobs.JobHandle dependency3 = .Dependency
		this._WriterHandle = constant90
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CollisionDetectionSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CollisionDetectionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


