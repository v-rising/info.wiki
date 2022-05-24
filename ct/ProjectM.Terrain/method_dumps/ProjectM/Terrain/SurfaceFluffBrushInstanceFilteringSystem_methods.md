Type: SurfaceFluffBrushInstanceFilteringSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffBrushInstanceFilteringSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Terrain.CalculateDirtyFluffChunksSystem existingSystem = world.GetExistingSystem<ProjectM.Terrain.CalculateDirtyFluffChunksSystem>()
		this._CalculateDirtyFluffSystem = existingSystem
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.FluffRenderer>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.EditorFluffRenderer>()
		local4[1] = componentType2

		[instruction error - managed method being called is null]
		this._SurfaceFluffsQuery = constant19
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffBrushInstanceFilteringSystem
	System.Void OnUpdate()
		ProjectM.Terrain.CalculateDirtyFluffChunksSystem _CalculateDirtyFluffSystem = this._CalculateDirtyFluffSystem
		ulong local2 = 0

		Unity.Collections.NativeMultiHashMap`2<ProjectM.Terrain.TerrainChunk,ProjectM.Terrain.DirtyChunkFluffBounds> eventsAsync = .GetEventsAsync()

		Unity.Jobs.JobHandle dependency = .Dependency

		[instruction error - managed method being called is null]

		base.set_Dependency()

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.SurfaceBrushPerTile> bufferFromEntity = base.GetBufferFromEntity<ProjectM.Terrain.SurfaceBrushPerTile>()
		  = bufferFromEntity.

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.BatchedFluffSegmentData> componentTypeHandle = .GetComponentTypeHandle<ProjectM.Terrain.BatchedFluffSegmentData>()

		Unity.Entities.BufferTypeHandle`1<ProjectM.Terrain.BatchedFluffTiles> bufferTypeHandle = .GetBufferTypeHandle<ProjectM.Terrain.BatchedFluffTiles>()

		Unity.Entities.BufferTypeHandle`1<ProjectM.Terrain.BatchedChunkFluffEditorBrushes> bufferTypeHandle2 = .GetBufferTypeHandle<ProjectM.Terrain.BatchedChunkFluffEditorBrushes>()

		Unity.Entities.BufferTypeHandle`1<ProjectM.Terrain.BatchedFluffEntityData> bufferTypeHandle3 = .GetBufferTypeHandle<ProjectM.Terrain.BatchedFluffEntityData>()
		Unity.Entities.EntityQuery _SurfaceFluffsQuery = this._SurfaceFluffsQuery

		Unity.Jobs.JobHandle dependency2 = .Dependency

		Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.Terrain.SurfaceFluffBrushInstanceFilteringSystem/CheckDominantBrushJob>()

		base.set_Dependency()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffBrushInstanceFilteringSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffBrushInstanceFilteringSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


