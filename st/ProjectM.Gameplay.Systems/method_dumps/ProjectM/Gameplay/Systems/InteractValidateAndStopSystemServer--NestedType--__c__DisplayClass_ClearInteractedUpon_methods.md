Type: <>c__DisplayClass_ClearInteractedUpon


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_ClearInteractedUpon
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.InteractedUpon& interactedUpon)

		if (constant4 != 0)
		    System.Boolean blockBuildingDisassemble = interactedUpon.BlockBuildingDisassemble

		    this.SetComponentData<ProjectM.InteractedUpon>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_ClearInteractedUpon
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/<>c__DisplayClass11_0& displayClass)
		this.entityManager = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_ClearInteractedUpon
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/<>c__DisplayClass11_0& displayClass)
		displayClass.entityManager = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_ClearInteractedUpon
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_ClearInteractedUpon/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_ClearInteractedUpon
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_ClearInteractedUpon/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.InteractedUpon interactedUpon = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_ClearInteractedUpon
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer componentSystem, ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/<>c__DisplayClass11_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(InteractValidateAndStopSystemServer componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass11_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_ClearInteractedUpon
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_ClearInteractedUpon/ProjectM.Gameplay.Systems.RunWithoutJobSystem_000014F4$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_ClearInteractedUpon
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_ClearInteractedUpon <>c__DisplayClass_ClearInteractedUpon = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_ClearInteractedUpon>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_ClearInteractedUpon>()
		return


