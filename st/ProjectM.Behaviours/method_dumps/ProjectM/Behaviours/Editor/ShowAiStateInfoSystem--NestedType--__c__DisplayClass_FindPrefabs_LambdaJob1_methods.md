Type: <>c__DisplayClass_FindPrefabs_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Transforms.Translation& translation, ProjectM.Behaviours.BehaviourTreeState& behaviourTreeState)
		  = translation.
		  = translation.

		this.Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/<>c__DisplayClass18_1& displayClass)
		this.prefabs = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/<>c__DisplayClass18_1& displayClass)
		displayClass.prefabs = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Transforms.Translation translation = runtimes.For(local5) //(Int32 i)

		    ProjectM.Behaviours.BehaviourTreeState behaviourTreeState = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.Behaviours.Editor.ShowAiStateInfoSystem componentSystem, ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/<>c__DisplayClass18_1& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ShowAiStateInfoSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass18_1& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob1/ProjectM.Behaviours.Editor.RunWithoutJobSystem_000006C1$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob1 <>c__DisplayClass_FindPrefabs_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob1>()
		return


