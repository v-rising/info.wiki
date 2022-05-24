Type: <>c__DisplayClass_RemoveMetadataJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.RemoveMetadataEntitySystem/ProjectM.Gameplay.<>c__DisplayClass_RemoveMetadataJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity)

		System.Boolean boolean = this.Remove(entity) //(TKey key)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.RemoveMetadataEntitySystem/ProjectM.Gameplay.<>c__DisplayClass_RemoveMetadataJob
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.RemoveMetadataEntitySystem/<>c__DisplayClass3_0& displayClass)
		this.activeMetadatas = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.RemoveMetadataEntitySystem/ProjectM.Gameplay.<>c__DisplayClass_RemoveMetadataJob
	System.Void WriteToDisplayClass(ProjectM.Gameplay.RemoveMetadataEntitySystem/<>c__DisplayClass3_0& displayClass)
		displayClass.activeMetadatas = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.RemoveMetadataEntitySystem/ProjectM.Gameplay.<>c__DisplayClass_RemoveMetadataJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		[instruction error - managed method being called is null]
		this._runtimes = local4

		this.IterateEntities(chunk, local4) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.RemoveMetadataEntitySystem/ProjectM.Gameplay.<>c__DisplayClass_RemoveMetadataJob
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.RemoveMetadataEntitySystem/ProjectM.Gameplay.<>c__DisplayClass_RemoveMetadataJob/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.RemoveMetadataEntitySystem/ProjectM.Gameplay.<>c__DisplayClass_RemoveMetadataJob
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.RemoveMetadataEntitySystem componentSystem, ProjectM.Gameplay.RemoveMetadataEntitySystem/<>c__DisplayClass3_0& displayClass)

		[instruction error - managed method being called is null]

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass3_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.RemoveMetadataEntitySystem/ProjectM.Gameplay.<>c__DisplayClass_RemoveMetadataJob
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.RemoveMetadataEntitySystem/ProjectM.Gameplay.<>c__DisplayClass_RemoveMetadataJob/ProjectM.Gameplay.RunWithoutJobSystem_00000F8B$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.RemoveMetadataEntitySystem/ProjectM.Gameplay.<>c__DisplayClass_RemoveMetadataJob
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.RemoveMetadataEntitySystem/ProjectM.Gameplay.<>c__DisplayClass_RemoveMetadataJob <>c__DisplayClass_RemoveMetadataJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.RemoveMetadataEntitySystem/ProjectM.Gameplay.<>c__DisplayClass_RemoveMetadataJob>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.RemoveMetadataEntitySystem/ProjectM.Gameplay.<>c__DisplayClass_RemoveMetadataJob>()
		return


