Type: CalculateDirtyFluffChunksSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CalculateDirtyFluffChunksSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Terrain.TerrainManager existingSystem = world.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.DirtyTileBoundsManager existingSystem2 = world2.GetExistingSystem<ProjectM.DirtyTileBoundsManager>()
		this._DirtyTileBoundsManager = existingSystem2
		ulong local7 = 0
		System.Int32 4 = 4

		..ctor(0x800, 4) //(Int32 capacity, Allocator allocator)
		this._DirtyEventsByChunk = local7
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CalculateDirtyFluffChunksSystem
	System.Void OnDestroy()

		.Complete()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CalculateDirtyFluffChunksSystem
	Unity.Collections.NativeMultiHashMap`2<ProjectM.Terrain.TerrainChunk,ProjectM.Terrain.DirtyChunkFluffBounds> GetEventsAsync(Unity.Jobs.JobHandle& inputDeps)
		  = inputDeps.
		il2cppMethodInfo. = 
		  = inputDeps.
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CalculateDirtyFluffChunksSystem
	System.Void AddInputJobHandle(Unity.Jobs.JobHandle inputDeps)
		Unity.Jobs.JobHandle _InputHandle = this._InputHandle

		[instruction error - managed method being called is null]
		this._InputHandle = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CalculateDirtyFluffChunksSystem
	System.Void OnUpdate()
		ulong local1 = 0

		.Complete()
		ulong local3 = 0
		this._InputHandle = local3
		this._InputHandle.version = local3

		Unity.Jobs.JobHandle dependency = .Dependency
		Unity.Jobs.JobHandle _HashMapJobHandle = this._HashMapJobHandle

		[instruction error - managed method being called is null]

		base.set_Dependency()
		ulong local11 = 0
		this._HashMapJobHandle = local11
		this._HashMapJobHandle.version = local11
		ProjectM.DirtyTileBoundsManager _DirtyTileBoundsManager = this._DirtyTileBoundsManager
		ulong local13 = 0

		Unity.Collections.NativeList`1<ProjectM.BoundsMinMax> mergedDirtyTileBoundsAsync = .GetMergedDirtyTileBoundsAsync()
		ProjectM.Terrain.TerrainManager _TerrainManager = this._TerrainManager

		ProjectM.Terrain.TerrainChunkLookup chunksAsync = .GetChunksAsync()

		Unity.Jobs.JobHandle dependency2 = .Dependency

		[instruction error - managed method being called is null]

		base.set_Dependency()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Terrain.LargestFluffBounds> componentDataFromEntity = base.GetComponentDataFromEntity<ProjectM.Terrain.LargestFluffBounds>()

		Unity.Jobs.JobHandle dependency3 = base.Dependency

		Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobExtensions.Schedule<ProjectM.Terrain.CalculateDirtyFluffChunksSystem/CalculateDirtyFluffChunksJob>()

		base.set_Dependency()

		Unity.Jobs.JobHandle dependency4 = base.Dependency
		ProjectM.Terrain.TerrainManager _TerrainManager2 = this._TerrainManager
		this._HashMapJobHandle = constant38

		Unity.Jobs.JobHandle dependency5 = base.Dependency

		_TerrainManager2.AddInputJobHandle()
		ProjectM.DirtyTileBoundsManager _DirtyTileBoundsManager2 = this._DirtyTileBoundsManager

		Unity.Jobs.JobHandle dependency6 = _TerrainManager2.Dependency

		_DirtyTileBoundsManager2.AddInputJobHandle()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CalculateDirtyFluffChunksSystem
	static System.Boolean CheckIfSegmentIsDirty(Unity.Collections.NativeMultiHashMap`2<ProjectM.Terrain.TerrainChunk,ProjectM.Terrain.DirtyChunkFluffBounds>& groupedDirtyEvents, ProjectM.Terrain.TerrainChunk& terrainChunk, ProjectM.BoundsMinMax& boundsToCheck, Unity.Entities.Entity& terrainEntity, ProjectM.BoundsMinMax& dirtyBounds)
		ulong local5 = 0
		ulong local6 = 0

		[instruction error - managed method being called is null]
		terrainEntity.Index = local5

		System.Boolean boolean = local6.TryGetFirstValue()

		if (boolean != False)
		    terrainEntity.Index = boolean
		    ulong local10 = 0

		    [instruction error - managed method being called is null]

		    ProjectM.BoundsMinMax boundsMinMax = local6.Offset(local10) //(int2 tileOffset)
		    ulong local13 = 0

		    ProjectM.BoundsMinMax boundsMinMax2 = ProjectM.BoundsMinMax.Intersection(local6, local10) //(BoundsMinMax bounds1, BoundsMinMax bounds2)
		    ulong local16 = 0

		    System.Boolean isEmpty = local6.IsEmpty()

		    if (isEmpty == False)

		        if (local13 != 0)

		            ProjectM.BoundsMinMax boundsMinMax3 = ProjectM.BoundsMinMax.Combine(local6, local16) //(BoundsMinMax bounds1, BoundsMinMax bounds2)
		        else
		        endif
                
		    endif
            

		    System.Boolean boolean2 = local6.TryGetNextValue()

		    if (boolean2 == False)
		    else
		        ulong local21 = 0
		    endif
            
		    return local21



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CalculateDirtyFluffChunksSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CalculateDirtyFluffChunksSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


