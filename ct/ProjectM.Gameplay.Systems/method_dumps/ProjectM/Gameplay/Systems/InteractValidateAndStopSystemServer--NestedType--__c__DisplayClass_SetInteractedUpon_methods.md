Type: <>c__DisplayClass_SetInteractedUpon


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_SetInteractedUpon
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.SpellTarget& interactTarget, ProjectM.EntityOwner& entityOwner)

		if (interactTarget.IsInteractableSpell != False)

		    if (interactTarget.DestroyIfNotInteractable != False)

		        System.Boolean boolean = this.HasComponent<ProjectM.InteractedUpon>()

		        if (boolean != False)

		            ProjectM.InteractedUpon componentData = .GetComponentData<ProjectM.InteractedUpon>()
		            System.Boolean blockBuildingDisassemble = componentData.BlockBuildingDisassemble
		            ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer <>4__this = this.<>4__this

		            Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		            .SetComponentData<ProjectM.InteractedUpon>()
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_SetInteractedUpon
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/<>c__DisplayClass11_0& displayClass)
		ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_SetInteractedUpon
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/<>c__DisplayClass11_0& displayClass)
		ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_SetInteractedUpon
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_SetInteractedUpon/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_SetInteractedUpon
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_SetInteractedUpon/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.SpellTarget spellTarget = .For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_SetInteractedUpon
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer componentSystem, ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/<>c__DisplayClass11_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(InteractValidateAndStopSystemServer componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass11_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_SetInteractedUpon
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_SetInteractedUpon <>c__DisplayClass_SetInteractedUpon = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_SetInteractedUpon>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_SetInteractedUpon>()
		return


