Type: <>c__DisplayClass_WriteHeightTile


	Generated Pseudocode:

	Declaring Type: ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_WriteHeightTile
	System.Void OriginalLambdaBody(ProjectM.Height& height, Unity.Transforms.Translation& translation)
		ulong local3 = 0
		ulong local4 = 0
		  = translation.
		ulong local7 = 0
		ulong local9 = 0
		ulong local11 = 0

		if (local11 != 0)

		    if (local9 != 0)

		        if (local7 != 0)
		              = translation.
		        endif
                
		          = translation.

		        Unity.Mathematics.float2 float2 = ProjectM.Tiles.SpaceConversion.WorldToTileUnsnapped(local9) //(float2 pos)

		        Unity.Mathematics.float2 float22 = Unity.Mathematics.math.floor(local9) //(float2 x)
		        ulong local16 = 0

		        Unity.Mathematics.float2 float23 = Unity.Mathematics.math.floor(local9) //(float2 x)
		        il2cppMethodInfo -= 
		        float23 -= local16
		        System.Boolean local18 = il2cppMethodInfo == 1
		        System.Boolean local19 = float23 == 1

		        if (float23 == 0)
                    goto INSN_180ABD37D
                endif

		        INSN_180ABD37D:

		        [instruction error - managed method being called is null]
		          = this.
		        Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkGameplayHeights> gameplayHeights = this.gameplayHeights

		        ProjectM.Terrain.TerrainChunk.GetChunkTilesWithinWorldBounds<ProjectM.Terrain.ChunkGameplayHeights>()

		        Unity.Mathematics.float2 float24 = Unity.Mathematics.math.floor()

		        [instruction error - managed method being called is null]
		        Unity.Collections.NativeArray`1<ProjectM.Terrain.ChunkGameplayHeights> tileHeights = this.tileHeights
		          = tileHeights.

		        [instruction error - managed method being called is null]
		        Unity.Collections.NativeArray`1<ProjectM.Terrain.ChunkGameplayHeights> tileHeights2 = this.tileHeights
		          = tileHeights2.

		        [instruction error - managed method being called is null]
		        Unity.Collections.NativeArray`1<ProjectM.Terrain.ChunkGameplayHeights> tileHeights3 = this.tileHeights
		          = tileHeights3.

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (gameplayHeights <= gameplayHeights)
                    goto INSN_180ABD4FF
                endif
		        height.Value = gameplayHeights
		          = translation.
		        height.LastPosition.z = tileHeights3

		        INSN_180ABD4FF:
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_WriteHeightTile
	System.Void ReadFromDisplayClass(ProjectM.HeightCorrectionSystem/<>c__DisplayClass8_1& displayClass)
		ProjectM.Terrain.ChunkGameplayHeights defaultHeight = displayClass.defaultHeight
		  = displayClass.
		this.defaultHeight = defaultHeight
		this.terrainChunks = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkGameplayHeights> gameplayHeights = displayClass.gameplayHeights
		this.gameplayHeights = gameplayHeights
		this. = 
		Unity.Collections.NativeArray`1<ProjectM.Terrain.ChunkGameplayHeights> tileHeights = displayClass.tileHeights
		this.tileHeights = tileHeights
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_WriteHeightTile
	System.Void WriteToDisplayClass(ProjectM.HeightCorrectionSystem/<>c__DisplayClass8_1& displayClass)
		ProjectM.Terrain.ChunkGameplayHeights defaultHeight = this.defaultHeight
		  = this.
		displayClass.defaultHeight = defaultHeight
		displayClass.terrainChunks = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkGameplayHeights> gameplayHeights = this.gameplayHeights
		displayClass.gameplayHeights = gameplayHeights
		displayClass. = 
		Unity.Collections.NativeArray`1<ProjectM.Terrain.ChunkGameplayHeights> tileHeights = this.tileHeights
		displayClass.tileHeights = tileHeights
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_WriteHeightTile
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = runtime

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_WriteHeightTile
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_WriteHeightTile/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Height height = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_WriteHeightTile
	System.Void ScheduleTimeInitialize(ProjectM.HeightCorrectionSystem componentSystem, ProjectM.HeightCorrectionSystem/<>c__DisplayClass8_1& displayClass)
		ulong local3 = 0

		.ScheduleTimeInitialize(componentSystem, local3) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass8_1& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_WriteHeightTile
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_WriteHeightTile/ProjectM.RunWithoutJobSystem_0000004D$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_WriteHeightTile
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_WriteHeightTile <>c__DisplayClass_WriteHeightTile = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_WriteHeightTile>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_WriteHeightTile>()
		return


