Type: SurfaceFluffFilteringSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffFilteringSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Terrain.CalculateDirtyFluffChunksSystem existingSystem = world.GetExistingSystem<ProjectM.Terrain.CalculateDirtyFluffChunksSystem>()
		this._CalculateDirtyFluffSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.Terrain.RenderFluffBarrier existingSystem2 = world2.GetExistingSystem<ProjectM.Terrain.RenderFluffBarrier>()
		this._RenderFluffBarrier = existingSystem2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.FluffRenderer>()
		local7[0] = componentType

		[instruction error - managed method being called is null]
		this._SurfaceFluffsQuery = constant20
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffFilteringSystem
	System.Void OnUpdate()
		ulong local1 = 0

		System.Boolean boolean = base.HasSingleton<ProjectM.Terrain.DisableFluffSingleton>()

		if (boolean == False)
		    ProjectM.Terrain.CalculateDirtyFluffChunksSystem _CalculateDirtyFluffSystem = this._CalculateDirtyFluffSystem

		    Unity.Collections.NativeMultiHashMap`2<ProjectM.Terrain.TerrainChunk,ProjectM.Terrain.DirtyChunkFluffBounds> eventsAsync = .GetEventsAsync()

		    Unity.Jobs.JobHandle dependency = .Dependency

		    [instruction error - managed method being called is null]

		    base.set_Dependency()

		    Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.SurfaceFluffAllowance> bufferFromEntity = base.GetBufferFromEntity<ProjectM.Terrain.SurfaceFluffAllowance>()
		      = bufferFromEntity.

		    Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.BatchedFluffSegmentData> componentTypeHandle = .GetComponentTypeHandle<ProjectM.Terrain.BatchedFluffSegmentData>()

		    Unity.Entities.BufferTypeHandle`1<ProjectM.Terrain.BatchedFluffTiles> bufferTypeHandle = .GetBufferTypeHandle<ProjectM.Terrain.BatchedFluffTiles>()

		    Unity.Entities.BufferTypeHandle`1<ProjectM.Terrain.BatchedFluffEntityData> bufferTypeHandle2 = .GetBufferTypeHandle<ProjectM.Terrain.BatchedFluffEntityData>()

		    Unity.Entities.BufferTypeHandle`1<ProjectM.Terrain.BatchedFluffVisibilities> bufferTypeHandle3 = .GetBufferTypeHandle<ProjectM.Terrain.BatchedFluffVisibilities>()

		    Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.BatchedFluffBatchData> componentTypeHandle2 = .GetComponentTypeHandle<ProjectM.Terrain.BatchedFluffBatchData>()
		    Unity.Entities.EntityQuery _SurfaceFluffsQuery = this._SurfaceFluffsQuery

		    Unity.Jobs.JobHandle dependency2 = .Dependency

		    Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.Terrain.SurfaceFluffFilteringSystem/FilterSurfaceFluffsJob>()

		    base.set_Dependency()
		    ProjectM.Terrain.RenderFluffBarrier _RenderFluffBarrier = this._RenderFluffBarrier

		    Unity.Jobs.JobHandle dependency3 = .Dependency

		    _RenderFluffBarrier.AddJobHandleForProducer()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffFilteringSystem
	static System.Boolean CheckRootBounds(Unity.Collections.NativeArray`1<ProjectM.Terrain.SurfaceFluffAllowance>& fluffAllowance, ProjectM.BoundsMinMax bounds)

		if ( < )

		    if (local5 < constant3)

		        System.Int32 int32 = ProjectM.Tiles.SpaceConversion.ChunkTileToIndex()
		        System.Boolean local9 = int32 == 1
		        local5 += 1
		    endif
            
		     += 1
		endif
        
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffFilteringSystem
	static System.Boolean CheckRootBounds(Unity.Collections.NativeArray`1<ProjectM.Terrain.SurfaceFluffAllowance>& fluffAllowance, System.Int32 localChunkX, System.Int32 localChunkY)
		localChunkX = localChunkY

		System.Int32 int32 = ProjectM.Tiles.SpaceConversion.ChunkTileToIndex(localChunkX, localChunkX) //(Int32 x, Int32 y)
		localChunkX = int32
		System.Boolean local5 = localChunkX == 1
		return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffFilteringSystem
	static System.Boolean CheckExtendBounds(Unity.Collections.NativeArray`1<ProjectM.Terrain.SurfaceFluffAllowance>& fluffAllowance, ProjectM.BoundsMinMax bounds)

		if ( < )

		    if (local5 < constant3)

		        System.Int32 int32 = ProjectM.Tiles.SpaceConversion.ChunkTileToIndex()
		        local5 += 1
		    endif
            
		     += 1
		endif
        
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffFilteringSystem
	static System.Boolean CheckExtendBounds(Unity.Collections.NativeArray`1<ProjectM.Terrain.SurfaceFluffAllowance>& fluffAllowance, System.Int32 localChunkX, System.Int32 localChunkY)
		localChunkX = localChunkY

		System.Int32 int32 = ProjectM.Tiles.SpaceConversion.ChunkTileToIndex(localChunkX, localChunkX) //(Int32 x, Int32 y)
		localChunkX = int32
		return constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffFilteringSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffFilteringSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


