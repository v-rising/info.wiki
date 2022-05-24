Type: SurfaceFluffBrushFilteringSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffBrushFilteringSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Terrain.CalculateDirtyFluffChunksSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.Terrain.CalculateDirtyFluffChunksSystem>()
		this._CalculateDirtyFluffSystem = orCreateSystem

		Unity.Entities.World world2 = base.World

		ProjectM.Terrain.RenderFluffBarrier existingSystem = world2.GetExistingSystem<ProjectM.Terrain.RenderFluffBarrier>()
		this._RenderFluffBarrier = existingSystem
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.FluffRenderer>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.EditorFluffRenderer>()
		local7[1] = componentType2

		[instruction error - managed method being called is null]
		this._SurfaceFluffParentsQuery = constant26
		Unity.Entities.ComponentType[] local11 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.FluffRenderer>()
		local11[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.EditorFluffRenderer>()
		local11[1] = componentType4

		[instruction error - managed method being called is null]
		ulong local15 = 0
		this._SurfaceFluffSubGroupsQuery = constant36
		System.Int32 4 = 4

		..ctor(128, 4) //(Int32 capacity, Allocator allocator)
		ulong local16 = 0
		this._AddedSegmentIds = local15
		System.Int32 4 = 4

		..ctor(128, 4) //(Int32 initialCapacity, Allocator allocator)
		ulong local17 = 0
		this._SegmentIdsToCheck = local16
		System.Int32 4 = 4

		..ctor(128, 4) //(Int32 initialCapacity, Allocator allocator)
		this._SegmentBrushDatas = local17
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffBrushFilteringSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffBrushFilteringSystem
	System.Void OnUpdate()

		if (constant2 == 0)
		endif
        
		ProjectM.Terrain.CalculateDirtyFluffChunksSystem _CalculateDirtyFluffSystem = this._CalculateDirtyFluffSystem
		ulong local2 = 0

		Unity.Collections.NativeMultiHashMap`2<ProjectM.Terrain.TerrainChunk,ProjectM.Terrain.DirtyChunkFluffBounds> eventsAsync = .GetEventsAsync()

		Unity.Jobs.JobHandle dependency = .Dependency

		[instruction error - managed method being called is null]

		base.set_Dependency()

		.Clear()

		.Clear()

		.Clear()
		ProjectM.Terrain.RenderFluffBarrier _RenderFluffBarrier = this._RenderFluffBarrier

		[instruction error - managed method being called is null]

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.BatchedFluffSegmentData> componentTypeHandle = .GetComponentTypeHandle<ProjectM.Terrain.BatchedFluffSegmentData>()
		Unity.Collections.NativeList`1<ProjectM.Terrain.SurfaceFluffBrushFilteringSystem/SegmentId> _SegmentIdsToCheck = this._SegmentIdsToCheck
		Unity.Entities.EntityQuery _SurfaceFluffParentsQuery = this._SurfaceFluffParentsQuery

		Unity.Jobs.JobHandle dependency2 = .Dependency

		Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.Terrain.SurfaceFluffBrushFilteringSystem/FindSegments>()

		base.set_Dependency()
		ulong local25 = 0

		[instruction error - managed method being called is null]
		System.IntPtr local26 = jobHandle.jobGroup

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.SurfaceBrushPerTile> bufferFromEntity = .GetBufferFromEntity<ProjectM.Terrain.SurfaceBrushPerTile>()
		Unity.Collections.NativeList`1<ProjectM.Terrain.SurfaceFluffBrushFilteringSystem/SegmentId> _SegmentIdsToCheck2 = this._SegmentIdsToCheck
		  = bufferFromEntity.

		Unity.Jobs.JobHandle dependency3 = .Dependency

		Unity.Jobs.JobHandle jobHandle2 = Unity.Jobs.IJobParallelForExtensions.Schedule<ProjectM.Terrain.SurfaceFluffBrushFilteringSystem/FilterSegmentByBrush>()

		base.set_Dependency()

		Unity.Entities.EntityTypeHandle entityTypeHandle = base.GetEntityTypeHandle()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.BatchedFluffSegmentData> componentTypeHandle2 = .GetComponentTypeHandle<ProjectM.Terrain.BatchedFluffSegmentData>()

		Unity.Entities.BufferTypeHandle`1<ProjectM.Terrain.BatchedChunkFluffEditorBrushes> bufferTypeHandle = .GetBufferTypeHandle<ProjectM.Terrain.BatchedChunkFluffEditorBrushes>()
		Unity.Entities.EntityQuery _SurfaceFluffSubGroupsQuery = this._SurfaceFluffSubGroupsQuery

		Unity.Jobs.JobHandle dependency4 = .Dependency

		Unity.Jobs.JobHandle jobHandle3 = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.Terrain.SurfaceFluffBrushFilteringSystem/SetBrushSegmentsEnabledJob>()

		base.set_Dependency()
		ProjectM.Terrain.RenderFluffBarrier _RenderFluffBarrier2 = this._RenderFluffBarrier

		Unity.Jobs.JobHandle dependency5 = .Dependency

		_RenderFluffBarrier2.AddJobHandleForProducer()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffBrushFilteringSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffBrushFilteringSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


