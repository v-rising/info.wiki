Type: HideScenerySystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.HideScenerySystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.SceneryObjectBlocker>()
		local1[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local1[1] = componentType2

		[instruction error - managed method being called is null]
		this._BlockersQuery = constant21
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.HideableSceneryObject>()
		local5[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Rendering.WorldRenderBounds>()
		local5[1] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ChunkComponent<Unity.Rendering.ChunkWorldRenderBounds>()
		local5[2] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<Unity.Rendering.DisableRendering>()
		local5[3] = componentType6

		[instruction error - managed method being called is null]
		this._DisabledSceneryObjectsQuery = constant34
		Unity.Entities.ComponentType[] local11 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.HideableSceneryObject>()
		local11[0] = componentType7

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<Unity.Rendering.WorldRenderBounds>()
		local11[1] = componentType8

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ChunkComponent<Unity.Rendering.ChunkWorldRenderBounds>()
		local11[2] = componentType9

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.Exclude<Unity.Rendering.DisableRendering>()
		local11[3] = componentType10

		[instruction error - managed method being called is null]
		this._EnabledSceneryObjectsQuery = constant46

		Unity.Entities.World world = base.World

		ProjectM.Terrain.RenderFluffBarrier existingSystem = world.GetExistingSystem<ProjectM.Terrain.RenderFluffBarrier>()
		this._Barrier = existingSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.HideScenerySystem
	System.Void OnUpdate()
		ulong local1 = 0
		ulong local2 = 0

		.Complete()

		Unity.Collections.NativeArray`1<Unity.Physics.Aabb> allBlockerAabbs = .GetAllBlockerAabbs()

		Unity.Jobs.JobHandle dependency = .Dependency

		[instruction error - managed method being called is null]

		base.set_Dependency()

		System.Int32 int32 = .CalculateChunkCount()
		System.Int32 10 = 10

		.UpdateChunkRange(int32, 10) //(Int32 chunkCountInQuery, Int32 maxChunksPerFrame)

		EntityCommandBufferSafe entityCommandBufferSafe = SafeECBExtensions.CreateCommandBufferSafe()

		if (constant22 > 0)
		    System.Int32 _GlobalCounter = this._GlobalCounter
		    _GlobalCounter += 1
		    this._GlobalCounter = _GlobalCounter
		    this._GlobalCounter = local2

		    Unity.Entities.EntityTypeHandle entityTypeHandle = base.GetEntityTypeHandle()

		    Unity.Entities.ComponentTypeHandle`1<Unity.Rendering.WorldRenderBounds> componentTypeHandle = .GetComponentTypeHandle<Unity.Rendering.WorldRenderBounds>()

		    Unity.Entities.ComponentTypeHandle`1<Unity.Rendering.ChunkWorldRenderBounds> componentTypeHandle2 = .GetComponentTypeHandle<Unity.Rendering.ChunkWorldRenderBounds>()
		    Unity.Entities.EntityQuery _EnabledSceneryObjectsQuery = this._EnabledSceneryObjectsQuery

		    Unity.Jobs.JobHandle dependency2 = .Dependency

		    Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.Terrain.HideScenerySystem/CheckIfBlockedJob>()

		    base.set_Dependency()
		endif
        

		Unity.Entities.EntityTypeHandle entityTypeHandle2 = base.GetEntityTypeHandle()

		Unity.Entities.ComponentTypeHandle`1<Unity.Rendering.WorldRenderBounds> componentTypeHandle3 = .GetComponentTypeHandle<Unity.Rendering.WorldRenderBounds>()

		Unity.Entities.ComponentTypeHandle`1<Unity.Rendering.ChunkWorldRenderBounds> componentTypeHandle4 = .GetComponentTypeHandle<Unity.Rendering.ChunkWorldRenderBounds>()
		Unity.Entities.EntityQuery _DisabledSceneryObjectsQuery = this._DisabledSceneryObjectsQuery

		Unity.Jobs.JobHandle dependency3 = .Dependency

		Unity.Jobs.JobHandle jobHandle2 = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.Terrain.HideScenerySystem/CheckIfNoLongerBlockedJob>()

		base.set_Dependency()

		Unity.Jobs.JobHandle dependency4 = .Dependency

		Unity.Jobs.JobHandle jobHandle3 = .Dispose()

		base.set_Dependency()
		Unity.Entities.EntityCommandBufferSystem _Barrier = this._Barrier

		Unity.Jobs.JobHandle dependency5 = .Dependency

		_Barrier.AddJobHandleForProducer()

		Unity.Jobs.JobHandle dependency6 = .Dependency
		this._LastFrameDependency = constant71
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.HideScenerySystem
	Unity.Collections.NativeArray`1<Unity.Physics.Aabb> GetAllBlockerAabbs(System.Int32& arrayLength, Unity.Jobs.JobHandle& jobHandle)
		ulong local3 = 0
		ulong local4 = 0

		System.Int32 int32 = .CalculateEntityCount()
		jobHandle.jobGroup = int32

		Unity.Collections.NativeArray`1<ProjectM.Terrain.SceneryObjectBlocker> nativeArray = .ToComponentDataArrayAsync<ProjectM.Terrain.SceneryObjectBlocker>()

		Unity.Collections.NativeArray`1<Unity.Transforms.LocalToWorld> nativeArray2 = .ToComponentDataArrayAsync<Unity.Transforms.LocalToWorld>()

		..ctor(local4, 3, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)

		System.Boolean boolean = arrayLength.System.Collections.Generic.ICollection<System.Collections.Generic.KeyValuePair<TKey,TValue>>.get_IsReadOnly()

		Unity.Jobs.JobHandle dependency = .Dependency

		[instruction error - managed method being called is null]
		ulong local19 = 0

		.ScheduleTimeInitialize()

		Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobExtensions.Schedule<ProjectM.Terrain.HideScenerySystem/ProjectM.Terrain.<>c__DisplayClass_GetAndConvertBlockersToWorldSpace>()
		il2cppMethodInfo. = constant28

		Unity.Jobs.JobHandle jobHandle2 = .Dispose()
		il2cppMethodInfo. = constant32

		Unity.Jobs.JobHandle jobHandle3 = .Dispose()
		il2cppMethodInfo. = constant35
		this. = constant35
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.HideScenerySystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.HideScenerySystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


