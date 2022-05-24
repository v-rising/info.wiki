Type: <>c__DisplayClass_TagActiveInteractables


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_TagActiveInteractables
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.SpellTarget& interactTarget)

		System.Boolean boolean = this.HasComponent()

		if (boolean != False)
		    Unity.Collections.NativeList`1<Unity.Entities.Entity> activeInteractables = this.activeInteractables

		    System.Boolean boolean2 = Unity.Collections.NativeArrayExtensions.Contains<Unity.Entities.Entity, Unity.Entities.Entity>()

		    if (boolean2 == False)

		        .Add()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_TagActiveInteractables
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/<>c__DisplayClass6_0& displayClass)
		  = displayClass.
		this.getInteractable = constant1
		Unity.Collections.NativeList`1<Unity.Entities.Entity> activeInteractables = displayClass.activeInteractables
		this. = 
		this.activeInteractables = activeInteractables
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_TagActiveInteractables
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/<>c__DisplayClass6_0& displayClass)
		  = this.
		displayClass.getInteractable = constant1
		Unity.Collections.NativeList`1<Unity.Entities.Entity> activeInteractables = this.activeInteractables
		displayClass. = 
		displayClass.activeInteractables = activeInteractables
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_TagActiveInteractables
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_TagActiveInteractables/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_TagActiveInteractables
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_TagActiveInteractables/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.SpellTarget spellTarget = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_TagActiveInteractables
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.InteractSystemClient_Sequences componentSystem, ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/<>c__DisplayClass6_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(InteractSystemClient_Sequences componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass6_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_TagActiveInteractables
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_TagActiveInteractables/ProjectM.Gameplay.Systems.RunWithoutJobSystem_000014C8$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_TagActiveInteractables
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_TagActiveInteractables <>c__DisplayClass_TagActiveInteractables = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_TagActiveInteractables>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_TagActiveInteractables>()
		return


