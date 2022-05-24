Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ResetBuffAgeEventSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.CreateResetBuffAgeNetworkEvent& evt)

		System.Boolean boolean = .HasComponent()

		if (boolean != False)

		    T item = .Item

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)

		        ProjectM.ControlledBy item2 = .Item

		        System.Boolean boolean3 = .HasComponent()

		        if (boolean3 != False)

		            ProjectM.Network.NetworkId item3 = .Item

		            T item4 = .Item
		              = .
		              = .
		              = .
		              = .
		              = .
		              = .
		              = .

		            Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.ResetBuffAgeServerEvent>()
		        endif
                
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ResetBuffAgeEventSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ResetBuffAgeEventSystem_Server/<>c__DisplayClass3_0& displayClass)
		EntityCommandBufferSafe postUpdateCommandBuffer = displayClass.postUpdateCommandBuffer
		this.postUpdateCommandBuffer = postUpdateCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ResetBuffAgeEventSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ResetBuffAgeEventSystem_Server/<>c__DisplayClass3_0& displayClass)
		displayClass.postUpdateCommandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ResetBuffAgeEventSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.ResetBuffAgeEventSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ResetBuffAgeEventSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ResetBuffAgeEventSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.CreateResetBuffAgeNetworkEvent createResetBuffAgeNetworkEvent = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ResetBuffAgeEventSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ResetBuffAgeEventSystem_Server componentSystem, ProjectM.ResetBuffAgeEventSystem_Server/<>c__DisplayClass3_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ResetBuffAgeEventSystem_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass3_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.NetworkId> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Network.NetworkId>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_NetworkId_0 = constant15
		this._ComponentDataFromEntity_NetworkId_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Buff> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Buff>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Buff_1 = constant19
		this._ComponentDataFromEntity_Buff_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ControlledBy> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.ControlledBy>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_ControlledBy_2 = constant23
		this._ComponentDataFromEntity_ControlledBy_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.User> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.Network.User>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_User_3 = constant25
		this._ComponentDataFromEntity_User_3.m_Cache = m_Cache4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ResetBuffAgeEventSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ResetBuffAgeEventSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_0000038E$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ResetBuffAgeEventSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ResetBuffAgeEventSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ResetBuffAgeEventSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ResetBuffAgeEventSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


