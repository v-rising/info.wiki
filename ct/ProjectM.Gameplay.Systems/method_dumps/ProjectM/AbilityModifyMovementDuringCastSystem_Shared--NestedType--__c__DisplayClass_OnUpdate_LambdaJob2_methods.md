Type: <>c__DisplayClass_OnUpdate_LambdaJob2


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.ModifyMovementDuringCastActive& modifyMovementDuringCastActive)
		Unity.Entities.Entity character = modifyMovementDuringCastActive.Character
		ulong local4 = 0

		System.Boolean boolean = .HasComponent(character) //(Entity entity)

		if (boolean != False)
		    Unity.Entities.Entity ability = modifyMovementDuringCastActive.Ability

		    System.Boolean boolean2 = .HasComponent(ability) //(Entity entity)

		    if (boolean2 != False)
		        Unity.Entities.Entity ability2 = modifyMovementDuringCastActive.Ability

		        System.Boolean boolean3 = .HasComponent(ability2) //(Entity entity)

		        if (boolean3 != False)

		            T item = .Item
		              = .
		              = .
		              = .
		              = .
		              = .
		              = .

		            [instruction error - managed method being called is null]

		            T item2 = .Item

		            System.Single totalDuration = .TotalDuration

		            if ( <= totalDuration)

		                System.Single single = .Evaluate()
		                ulong local20 = 0

		                if (constant22 > local20)
		                endif
                        

		                if (single <= 1)
                            goto INSN_181BE228B
                        endif

		                .set_Item()
		            else
		                EntityCommandBufferSafe commandBuffer = this.commandBuffer
		                ulong local25 = 0

		                ProjectM.Shared.DestroyUtility.Destroy(commandBuffer, entity, local25) //(EntityCommandBufferSafe commandBuffer, Entity entity, DestroyDebugReason debugReason)
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void ReadFromDisplayClass(ProjectM.AbilityModifyMovementDuringCastSystem_Shared/<>c__DisplayClass5_0& displayClass)
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		System.Double serverTime = displayClass.serverTime
		this.serverTime = serverTime
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void WriteToDisplayClass(ProjectM.AbilityModifyMovementDuringCastSystem_Shared/<>c__DisplayClass5_0& displayClass)
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.serverTime = constant1
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.ModifyMovementDuringCastActive modifyMovementDuringCastActive = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void ScheduleTimeInitialize(ProjectM.AbilityModifyMovementDuringCastSystem_Shared componentSystem, ProjectM.AbilityModifyMovementDuringCastSystem_Shared/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AbilityModifyMovementDuringCastSystem_Shared componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Movement> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Movement>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Movement_0 = constant13
		this._ComponentDataFromEntity_Movement_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityState> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.AbilityState>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_AbilityState_1 = constant17
		this._ComponentDataFromEntity_AbilityState_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ModifyMovementDuringCastData> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.ModifyMovementDuringCastData>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_ModifyMovementDuringCastData_2 = constant19
		this._ComponentDataFromEntity_ModifyMovementDuringCastData_2.m_Cache = m_Cache3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2/ProjectM.RunWithoutJobSystem_00000141$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2 <>c__DisplayClass_OnUpdate_LambdaJob2 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2>()
		return


