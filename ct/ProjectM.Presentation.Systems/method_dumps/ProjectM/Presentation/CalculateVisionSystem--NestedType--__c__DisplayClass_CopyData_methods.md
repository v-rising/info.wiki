Type: <>c__DisplayClass_CopyData


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CalculateVisionSystem/ProjectM.Presentation.<>c__DisplayClass_CopyData
	System.Void OriginalLambdaBody()
		System.Int32 104 = 104
		System.Int32 104 = 104
		ProjectM.Terrain.TerrainChunkLookup terrainChunks = this.terrainChunks
		ulong local4 = 0
		  = this.

		..ctor()
		ProjectM.Terrain.TerrainChunkLookup terrainChunks2 = this.terrainChunks
		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkGameplayHeights> heightsAccessor = this.heightsAccessor
		  = this.

		..ctor(heightsAccessor, terrainChunks2) //(BufferFromEntity`1 bufferAccessor, TerrainChunkLookup terrainChunks)
		ulong local8 = 0

		System.Boolean boolean = ProjectM.Tiles.TileUtility.InsideMap()

		if (boolean == False)
		else

		    ProjectM.Terrain.ChunkGameplayHeights chunkGameplayHeights = .Step(local8) //(int2 worldTile)

		    ProjectM.Terrain.ChunkLineOfSight chunkLineOfSight = .Step(local8) //(int2 worldTile)

		    [instruction error - managed method being called is null]
		endif
        
		local4.m_value = chunkLineOfSight
		local4 += 1
		local4 += 8
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CalculateVisionSystem/ProjectM.Presentation.<>c__DisplayClass_CopyData
	System.Void ReadFromDisplayClass(ProjectM.Presentation.CalculateVisionSystem/<>c__DisplayClass12_0& displayClass)
		Unity.Mathematics.int2 textureBottomLeftCornerTile = displayClass.textureBottomLeftCornerTile
		  = displayClass.
		this.textureBottomLeftCornerTile = textureBottomLeftCornerTile
		this.collisionAccessor = constant1
		this. = 
		  = displayClass.
		ProjectM.Terrain.TerrainChunkLookup terrainChunks = displayClass.terrainChunks
		this.terrainChunks = terrainChunks
		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkGameplayHeights> heightsAccessor = displayClass.heightsAccessor
		this.heightsAccessor = heightsAccessor
		this. = 
		Unity.Collections.NativeArray`1<ProjectM.Presentation.CalculateVisionSystem/LosData> visionArray = displayClass.visionArray
		this.visionArray = visionArray
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CalculateVisionSystem/ProjectM.Presentation.<>c__DisplayClass_CopyData
	System.Void Execute()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CalculateVisionSystem/ProjectM.Presentation.<>c__DisplayClass_CopyData
	System.Void ScheduleTimeInitialize(ProjectM.Presentation.CalculateVisionSystem componentSystem, ProjectM.Presentation.CalculateVisionSystem/<>c__DisplayClass12_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass12_0& displayClass)
		return


