Type: <>c__DisplayClass_InterruptModifyMovementDuringCast


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InterruptModifyMovementDuringCast
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.ModifyMovementDuringCastActive& modifyMovementDuringCastActive)
		ulong local3 = 0

		if (this.s_RunWithoutJobSystemDelegateFieldBurst > local3)
		    //UNKNOWN CLASS OFFSET READ HERE

		    [instruction error - managed method being called is null]

		    if (constant1 == 0)
		        local3 += 1
		        local3 += 24
		    else
		        EntityCommandBufferSafe commandBuffer = this.commandBuffer
		        ulong local8 = 0

		        ProjectM.Shared.DestroyUtility.Destroy(commandBuffer, entity, local8) //(EntityCommandBufferSafe commandBuffer, Entity entity, DestroyDebugReason debugReason)
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InterruptModifyMovementDuringCast
	System.Void ReadFromDisplayClass(ProjectM.AbilityModifyMovementDuringCastSystem_Shared/<>c__DisplayClass5_0& displayClass)
		this.interruptedEvents = constant1
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InterruptModifyMovementDuringCast
	System.Void WriteToDisplayClass(ProjectM.AbilityModifyMovementDuringCastSystem_Shared/<>c__DisplayClass5_0& displayClass)
		displayClass.interruptedEvents = constant1
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InterruptModifyMovementDuringCast
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InterruptModifyMovementDuringCast/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InterruptModifyMovementDuringCast
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InterruptModifyMovementDuringCast/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.ModifyMovementDuringCastActive modifyMovementDuringCastActive = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InterruptModifyMovementDuringCast
	System.Void ScheduleTimeInitialize(ProjectM.AbilityModifyMovementDuringCastSystem_Shared componentSystem, ProjectM.AbilityModifyMovementDuringCastSystem_Shared/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AbilityModifyMovementDuringCastSystem_Shared componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InterruptModifyMovementDuringCast
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InterruptModifyMovementDuringCast/ProjectM.RunWithoutJobSystem_0000012F$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InterruptModifyMovementDuringCast
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InterruptModifyMovementDuringCast <>c__DisplayClass_InterruptModifyMovementDuringCast = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InterruptModifyMovementDuringCast>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InterruptModifyMovementDuringCast>()
		return


