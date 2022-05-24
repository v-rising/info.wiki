Type: <>c__DisplayClass_DestroyOnManualInterruptJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DestroyOnManualInterruptSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnManualInterruptJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Buff& buff)

		System.Boolean boolean = this.HasComponent()

		if (boolean != False)

		    T item = .Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    System.Boolean isInputPressed = .IsInputPressed()

		    if (isInputPressed != False)
		        Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		        ulong local12 = 0

		        ProjectM.Shared.DestroyUtility.Destroy(commandBuffer, entity, local12) //(EntityCommandBuffer commandBuffer, Entity entity, DestroyDebugReason debugReason)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DestroyOnManualInterruptSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnManualInterruptJob
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.DestroyOnManualInterruptSystem/<>c__DisplayClass0_0& displayClass)
		  = displayClass.
		this.getEntityInput = constant1
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this. = 
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DestroyOnManualInterruptSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnManualInterruptJob
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.DestroyOnManualInterruptSystem/<>c__DisplayClass0_0& displayClass)
		  = this.
		displayClass.getEntityInput = constant1
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass. = 
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DestroyOnManualInterruptSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnManualInterruptJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.DestroyOnManualInterruptSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnManualInterruptJob/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DestroyOnManualInterruptSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnManualInterruptJob
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.DestroyOnManualInterruptSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnManualInterruptJob/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DestroyOnManualInterruptSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnManualInterruptJob
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.DestroyOnManualInterruptSystem componentSystem, ProjectM.Gameplay.Systems.DestroyOnManualInterruptSystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(DestroyOnManualInterruptSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DestroyOnManualInterruptSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnManualInterruptJob
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.DestroyOnManualInterruptSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnManualInterruptJob/ProjectM.Gameplay.Systems.RunWithoutJobSystem_00001188$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DestroyOnManualInterruptSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnManualInterruptJob
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.DestroyOnManualInterruptSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnManualInterruptJob <>c__DisplayClass_DestroyOnManualInterruptJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.DestroyOnManualInterruptSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnManualInterruptJob>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.DestroyOnManualInterruptSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnManualInterruptJob>()
		return


