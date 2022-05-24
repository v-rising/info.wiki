Type: <>c__DisplayClass_ReplaceMapIconNamesByChunk


	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceMapIconNamesByChunkSystem/ProjectM.<>c__DisplayClass_ReplaceMapIconNamesByChunk
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.MapIconData& mapIconData, Unity.Transforms.Translation& translation)
		ulong local4 = 0
		  = translation.

		ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Terrain.TerrainChunk.FromPosition()
		StunLocalization.LocalizationKey headerLocalizedKey = mapIconData.HeaderLocalizedKey

		System.Boolean boolean = this.TryFind()

		if (boolean != False)
		    mapIconData.HeaderLocalizedKey = local4
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceMapIconNamesByChunkSystem/ProjectM.<>c__DisplayClass_ReplaceMapIconNamesByChunk
	System.Void ReadFromDisplayClass(ProjectM.ReplaceMapIconNamesByChunkSystem/<>c__DisplayClass2_0& displayClass)
		this.mapIconByChunkLookup = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceMapIconNamesByChunkSystem/ProjectM.<>c__DisplayClass_ReplaceMapIconNamesByChunk
	System.Void WriteToDisplayClass(ProjectM.ReplaceMapIconNamesByChunkSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.mapIconByChunkLookup = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceMapIconNamesByChunkSystem/ProjectM.<>c__DisplayClass_ReplaceMapIconNamesByChunk
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.ReplaceMapIconNamesByChunkSystem/ProjectM.<>c__DisplayClass_ReplaceMapIconNamesByChunk/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceMapIconNamesByChunkSystem/ProjectM.<>c__DisplayClass_ReplaceMapIconNamesByChunk
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ReplaceMapIconNamesByChunkSystem/ProjectM.<>c__DisplayClass_ReplaceMapIconNamesByChunk/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.MapIconData mapIconData = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceMapIconNamesByChunkSystem/ProjectM.<>c__DisplayClass_ReplaceMapIconNamesByChunk
	System.Void ScheduleTimeInitialize(ProjectM.ReplaceMapIconNamesByChunkSystem componentSystem, ProjectM.ReplaceMapIconNamesByChunkSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ReplaceMapIconNamesByChunkSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceMapIconNamesByChunkSystem/ProjectM.<>c__DisplayClass_ReplaceMapIconNamesByChunk
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ReplaceMapIconNamesByChunkSystem/ProjectM.<>c__DisplayClass_ReplaceMapIconNamesByChunk/ProjectM.RunWithoutJobSystem_00000DAF$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceMapIconNamesByChunkSystem/ProjectM.<>c__DisplayClass_ReplaceMapIconNamesByChunk
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ReplaceMapIconNamesByChunkSystem/ProjectM.<>c__DisplayClass_ReplaceMapIconNamesByChunk <>c__DisplayClass_ReplaceMapIconNamesByChunk = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ReplaceMapIconNamesByChunkSystem/ProjectM.<>c__DisplayClass_ReplaceMapIconNamesByChunk>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ReplaceMapIconNamesByChunkSystem/ProjectM.<>c__DisplayClass_ReplaceMapIconNamesByChunk>()
		return


