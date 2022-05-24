Type: <>c__DisplayClass_CopyTiles


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.TileLightSystem/ProjectM.Presentation.<>c__DisplayClass_CopyTiles
	System.Void OriginalLambdaBody(Unity.Entities.DynamicBuffer`1<ProjectM.Presentation.TileLightCollisionBuffer> tileLightCollisionBuffer, Unity.Transforms.LocalToWorld& localToWorld)
		ulong local3 = 0
		System.Int32 104 = 104
		ProjectM.Terrain.TerrainChunkLookup terrainChunks = this.terrainChunks
		ulong local5 = 0
		  = this.

		..ctor(local3, terrainChunks) //(BufferFromEntity`1 bufferAccessor, TerrainChunkLookup terrainChunks)
		  = localToWorld.
		  = localToWorld.
		  = localToWorld.

		Unity.Mathematics.float3 position = .Position
		System.Single single = position.z
		System.Int32 32 = 32

		Unity.Mathematics.int2 tileRectangleStartTile = ProjectM.Presentation.TileLightSystem.GetTileRectangleStartTile()

		Unity.Entities.DynamicBuffer`1<System.Boolean> dynamicBuffer = .Reinterpret<System.Boolean>()

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()
		ulong local17 = 0
		local17 += tileRectangleStartTile
		local17 += tileRectangleStartTile

		System.Boolean boolean = ProjectM.Tiles.TileUtility.InsideMap()

		if (boolean == False)
		else

		    ProjectM.Terrain.ChunkLineOfSight chunkLineOfSight = localToWorld.Step()
		    System.Boolean local21 = chunkLineOfSight != 0
		endif
        
		local17 += 1
		 += 1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.TileLightSystem/ProjectM.Presentation.<>c__DisplayClass_CopyTiles
	System.Void ReadFromDisplayClass(ProjectM.Presentation.TileLightSystem/<>c__DisplayClass2_0& displayClass)
		  = displayClass.
		this.collisionAccessor = constant1
		this. = 
		ProjectM.Terrain.TerrainChunkLookup terrainChunks = displayClass.terrainChunks
		this.terrainChunks = terrainChunks
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.TileLightSystem/ProjectM.Presentation.<>c__DisplayClass_CopyTiles
	System.Void WriteToDisplayClass(ProjectM.Presentation.TileLightSystem/<>c__DisplayClass2_0& displayClass)
		  = this.
		displayClass.collisionAccessor = constant1
		displayClass. = 
		ProjectM.Terrain.TerrainChunkLookup terrainChunks = this.terrainChunks
		displayClass.terrainChunks = terrainChunks
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.TileLightSystem/ProjectM.Presentation.<>c__DisplayClass_CopyTiles
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<T> runtime = .PrepareToExecuteOnEntitiesIn()

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = local6

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.TileLightSystem/ProjectM.Presentation.<>c__DisplayClass_CopyTiles
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Presentation.TileLightSystem/ProjectM.Presentation.<>c__DisplayClass_CopyTiles/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    Unity.Transforms.LocalToWorld localToWorld = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.TileLightSystem/ProjectM.Presentation.<>c__DisplayClass_CopyTiles
	System.Void ScheduleTimeInitialize(ProjectM.Presentation.TileLightSystem componentSystem, ProjectM.Presentation.TileLightSystem/<>c__DisplayClass2_0& displayClass)
		ulong local3 = 0

		.ScheduleTimeInitialize(componentSystem, local3) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.TileLightSystem/ProjectM.Presentation.<>c__DisplayClass_CopyTiles
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Presentation.TileLightSystem/ProjectM.Presentation.<>c__DisplayClass_CopyTiles/ProjectM.Presentation.RunWithoutJobSystem_00000222$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.TileLightSystem/ProjectM.Presentation.<>c__DisplayClass_CopyTiles
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Presentation.TileLightSystem/ProjectM.Presentation.<>c__DisplayClass_CopyTiles <>c__DisplayClass_CopyTiles = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Presentation.TileLightSystem/ProjectM.Presentation.<>c__DisplayClass_CopyTiles>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Presentation.TileLightSystem/ProjectM.Presentation.<>c__DisplayClass_CopyTiles>()
		return


