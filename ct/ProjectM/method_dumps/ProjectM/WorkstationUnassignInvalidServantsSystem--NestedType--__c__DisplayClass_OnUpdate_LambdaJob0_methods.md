Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.WorkstationUnassignInvalidServantsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.WorkstationAssignedServant& workstationAssignedServant)
		ulong local3 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if ( == 0)

		    ProjectM.ServantAssignedWorkstation item = this.Item

		    [instruction error - managed method being called is null]

		    if (item == 0)

		        System.Boolean boolean = .HasComponent()

		        if (boolean == False)

		            System.Boolean boolean2 = .HasComponent()

		            if (boolean2 != False)
                        goto INSN_18187AAF9
                    endif
		        endif
                
		        ulong local9 = 0

		        [instruction error - managed method being called is null]
		        workstationAssignedServant.ServantEntity = item
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.WorkstationUnassignInvalidServantsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.WorkstationUnassignInvalidServantsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.WorkstationUnassignInvalidServantsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.WorkstationUnassignInvalidServantsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.WorkstationAssignedServant workstationAssignedServant = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.WorkstationUnassignInvalidServantsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.WorkstationUnassignInvalidServantsSystem componentSystem)

		.ScheduleTimeInitialize(componentSystem) //(WorkstationUnassignInvalidServantsSystem componentSystem)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ServantAssignedWorkstation> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.ServantAssignedWorkstation>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_ServantAssignedWorkstation_0 = constant14
		this. = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Dead>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Dead_1 = constant18
		this._ComponentDataFromEntity_Dead_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_2 = constant20
		this._ComponentDataFromEntity_PrefabGUID_2.m_Cache = m_Cache3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.WorkstationUnassignInvalidServantsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.WorkstationUnassignInvalidServantsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00001B43$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.WorkstationUnassignInvalidServantsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.WorkstationUnassignInvalidServantsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.WorkstationUnassignInvalidServantsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.WorkstationUnassignInvalidServantsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


