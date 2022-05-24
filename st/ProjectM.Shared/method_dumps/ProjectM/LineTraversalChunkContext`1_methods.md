Type: LineTraversalChunkContext`1


	Generated Pseudocode:

	Declaring Type: ProjectM.LineTraversalChunkContext`1
	Unity.Entities.Entity get_CurrentChunkEntity()
		Unity.Entities.Entity _CurrentChunkEntity = this._CurrentChunkEntity
		return _CurrentChunkEntity



	Generated Pseudocode:

	Declaring Type: ProjectM.LineTraversalChunkContext`1
	ProjectM.BoundsMinMax get_ChunkBounds()
		this.<ChunkBounds>k__BackingField = constant1
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.LineTraversalChunkContext`1
	System.Void set_ChunkBounds(ProjectM.BoundsMinMax value)
		this.<ChunkBounds>k__BackingField = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.LineTraversalChunkContext`1
	System.Void .ctor(Unity.Entities.BufferFromEntity`1<T> bufferAccessor, ProjectM.Terrain.TerrainChunkLookup terrainChunks)
		ulong local3 = 0
		  = bufferAccessor.



	Generated Pseudocode:

	Declaring Type: ProjectM.LineTraversalChunkContext`1
	T Step(Unity.Mathematics.int2 worldTile)
		ulong local2 = 0
		ulong local3 = 0
		ulong local4 = 0

		System.Boolean local6 = .Contains(worldTile) //(int2 tile)

		if (local6 == False)
		    ulong local7 = 0

		    ProjectM.Terrain.TerrainChunk local8 = ProjectM.Terrain.TerrainChunk.FromWorldTile(worldTile) //(int2 worldTile)
		    ulong local9 = 0

		    [instruction error - managed method being called is null]
		    ulong local11 = 0
		    this.<ChunkBounds>k__BackingField = local10

		    System.Boolean local12 = .TryGetCoreChunk()

		    if (local12 == False)
		        ulong local13 = 0


