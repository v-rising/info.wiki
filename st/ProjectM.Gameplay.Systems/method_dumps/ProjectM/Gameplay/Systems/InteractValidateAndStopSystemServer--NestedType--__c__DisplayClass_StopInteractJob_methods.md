Type: <>c__DisplayClass_StopInteractJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_StopInteractJob
	System.Void OriginalLambdaBody(ProjectM.Network.StopInteractingWithObjectEvent& stopInteract, ProjectM.Network.FromCharacter& fromCharacter)
		ulong local3 = 0

		System.Boolean boolean = this.TryGetValue()

		if (boolean != False)
		    ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer <>4__this = this.<>4__this

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		    System.Boolean boolean2 = .Exists(local3) //(Entity entity)

		    if (boolean2 != False)
		        ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer <>4__this2 = this.<>4__this

		        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		        System.Boolean boolean3 = .HasComponent<ProjectM.UI.GoToHUDMenu>(local3) //(Entity entity)

		        if (boolean3 != False)
		            ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer <>4__this3 = this.<>4__this

		            Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		            System.Boolean boolean4 = .HasComponent<ProjectM.EntityOwner>(local3) //(Entity entity)

		            if (boolean4 != False)
		                ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer <>4__this4 = this.<>4__this

		                Unity.Entities.EntityManager entityManager4 = <>4__this4.EntityManager

		                ProjectM.EntityOwner componentData = .GetComponentData<ProjectM.EntityOwner>(local3) //(Entity entity)

		                [instruction error - managed method being called is null]

		                if (componentData != 0)
                            goto INSN_1806648BC
                        endif
		            endif
                    
		            EntityCommandBufferSafe buffer = this.buffer
		            ulong local26 = 0

		            ProjectM.Shared.DestroyUtility.Destroy(buffer, local3, local26) //(EntityCommandBufferSafe commandBuffer, Entity entity, DestroyDebugReason debugReason)
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_StopInteractJob
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/<>c__DisplayClass12_0& displayClass)
		ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer <>4__this = displayClass.<>4__this
		this.networkIdToEntityMap = constant1
		this.<>4__this = <>4__this
		EntityCommandBufferSafe buffer = displayClass.buffer
		this.buffer = buffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_StopInteractJob
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/<>c__DisplayClass12_0& displayClass)
		displayClass.networkIdToEntityMap = constant1
		ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		EntityCommandBufferSafe buffer = this.buffer
		displayClass.buffer = buffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_StopInteractJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_StopInteractJob/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_StopInteractJob
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_StopInteractJob/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Network.StopInteractingWithObjectEvent stopInteractingWithObjectEvent = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.FromCharacter fromCharacter = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody(stopInteractingWithObjectEvent, fromCharacter) //(StopInteractingWithObjectEvent& stopInteract, FromCharacter& fromCharacter)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_StopInteractJob
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer componentSystem, ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/<>c__DisplayClass12_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(InteractValidateAndStopSystemServer componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass12_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_StopInteractJob
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_StopInteractJob <>c__DisplayClass_StopInteractJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_StopInteractJob>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_StopInteractJob>()
		return


