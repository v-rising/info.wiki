Type: <>c__DisplayClass_InitializeMoveDuringCast


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityMoveDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeMoveDuringCast
	System.Void OriginalLambdaBody(ProjectM.AbilityCastStartedEvent& castStartedEvent)
		Unity.Entities.Entity ability = castStartedEvent.Ability

		System.Boolean boolean = .HasComponent(ability) //(Entity entity)

		if (boolean != False)
		    Unity.Entities.Entity ability2 = castStartedEvent.Ability

		    System.Boolean boolean2 = .HasComponent(ability2) //(Entity entity)

		    if (boolean2 != False)
		        Unity.Entities.Entity moveDuringCastActivePrefab = this.moveDuringCastActivePrefab

		        Unity.Entities.Entity entity = this.Instantiate(moveDuringCastActivePrefab) //(Entity e)
		        Unity.Entities.Entity ability3 = castStartedEvent.Ability

		        T item = .Item

		        this.SetComponent<ProjectM.MoveDuringCastActive>()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityMoveDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeMoveDuringCast
	System.Void ReadFromDisplayClass(ProjectM.AbilityMoveDuringCastSystem_Shared/<>c__DisplayClass5_0& displayClass)
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		Unity.Entities.Entity moveDuringCastActivePrefab = displayClass.moveDuringCastActivePrefab
		this.moveDuringCastActivePrefab = moveDuringCastActivePrefab
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityMoveDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeMoveDuringCast
	System.Void WriteToDisplayClass(ProjectM.AbilityMoveDuringCastSystem_Shared/<>c__DisplayClass5_0& displayClass)
		Unity.Entities.Entity moveDuringCastActivePrefab = this.moveDuringCastActivePrefab
		displayClass.moveDuringCastActivePrefab = moveDuringCastActivePrefab
		displayClass.commandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityMoveDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeMoveDuringCast
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.AbilityMoveDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeMoveDuringCast/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityMoveDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeMoveDuringCast
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AbilityMoveDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeMoveDuringCast/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.AbilityCastStartedEvent abilityCastStartedEvent = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityMoveDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeMoveDuringCast
	System.Void ScheduleTimeInitialize(ProjectM.AbilityMoveDuringCastSystem_Shared componentSystem, ProjectM.AbilityMoveDuringCastSystem_Shared/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AbilityMoveDuringCastSystem_Shared componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.MoveDuringCastData> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.MoveDuringCastData>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_MoveDuringCastData_0 = constant14
		this._ComponentDataFromEntity_MoveDuringCastData_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityCastTimeData> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.AbilityCastTimeData>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_AbilityCastTimeData_1 = constant18
		this._ComponentDataFromEntity_AbilityCastTimeData_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity3 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_Rotation_2 = constant20
		this._ComponentDataFromEntity_Rotation_2.m_Cache = m_Cache3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityMoveDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeMoveDuringCast
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityMoveDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeMoveDuringCast/ProjectM.RunWithoutJobSystem_00000153$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityMoveDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeMoveDuringCast
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityMoveDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeMoveDuringCast <>c__DisplayClass_InitializeMoveDuringCast = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AbilityMoveDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeMoveDuringCast>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AbilityMoveDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeMoveDuringCast>()
		return


