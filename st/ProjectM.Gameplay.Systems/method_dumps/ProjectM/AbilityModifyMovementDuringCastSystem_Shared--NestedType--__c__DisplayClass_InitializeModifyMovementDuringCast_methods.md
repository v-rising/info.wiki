Type: <>c__DisplayClass_InitializeModifyMovementDuringCast


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeModifyMovementDuringCast
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.AbilityCastStartedEvent& castStartedEvent)
		Unity.Entities.Entity ability = castStartedEvent.Ability

		System.Boolean boolean = .HasComponent(ability) //(Entity entity)

		if (boolean != False)
		    Unity.Entities.Entity modifyMovementDuringCastActivePrefab = this.modifyMovementDuringCastActivePrefab

		    Unity.Entities.Entity entity = this.Instantiate(modifyMovementDuringCastActivePrefab) //(Entity e)
		    Unity.Entities.Entity ability2 = castStartedEvent.Ability

		    this.SetComponent<ProjectM.ModifyMovementDuringCastActive>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeModifyMovementDuringCast
	System.Void ReadFromDisplayClass(ProjectM.AbilityModifyMovementDuringCastSystem_Shared/<>c__DisplayClass5_0& displayClass)
		Unity.Entities.Entity modifyMovementDuringCastActivePrefab = displayClass.modifyMovementDuringCastActivePrefab
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.modifyMovementDuringCastActivePrefab = modifyMovementDuringCastActivePrefab
		System.Double serverTime = displayClass.serverTime
		this.serverTime = serverTime
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeModifyMovementDuringCast
	System.Void WriteToDisplayClass(ProjectM.AbilityModifyMovementDuringCastSystem_Shared/<>c__DisplayClass5_0& displayClass)
		Unity.Entities.Entity modifyMovementDuringCastActivePrefab = this.modifyMovementDuringCastActivePrefab
		displayClass.modifyMovementDuringCastActivePrefab = modifyMovementDuringCastActivePrefab
		System.Double serverTime = this.serverTime
		displayClass.serverTime = serverTime
		displayClass.commandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeModifyMovementDuringCast
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeModifyMovementDuringCast/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeModifyMovementDuringCast
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeModifyMovementDuringCast/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.AbilityCastStartedEvent abilityCastStartedEvent = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeModifyMovementDuringCast
	System.Void ScheduleTimeInitialize(ProjectM.AbilityModifyMovementDuringCastSystem_Shared componentSystem, ProjectM.AbilityModifyMovementDuringCastSystem_Shared/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AbilityModifyMovementDuringCastSystem_Shared componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ModifyMovementDuringCastData> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.ModifyMovementDuringCastData>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_ModifyMovementDuringCastData_0 = constant10
		this._ComponentDataFromEntity_ModifyMovementDuringCastData_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeModifyMovementDuringCast
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeModifyMovementDuringCast/ProjectM.RunWithoutJobSystem_00000138$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeModifyMovementDuringCast
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeModifyMovementDuringCast <>c__DisplayClass_InitializeModifyMovementDuringCast = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeModifyMovementDuringCast>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeModifyMovementDuringCast>()
		return


