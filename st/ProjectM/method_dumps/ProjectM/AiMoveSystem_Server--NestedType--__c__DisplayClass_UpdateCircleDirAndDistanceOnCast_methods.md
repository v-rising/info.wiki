Type: <>c__DisplayClass_UpdateCircleDirAndDistanceOnCast


	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_UpdateCircleDirAndDistanceOnCast
	System.Void OriginalLambdaBody(ProjectM.AbilityCastFinishedEvent& castFinishedEvent)

		System.Boolean boolean = .HasComponent()

		if (boolean == False)

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)

		        T item = .Item
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .

		        if (item == 1)
		              = .
		              = .
		              = .
		              = .

		            if (item < 1)

		                .UpdateCircleDirectionAndDistance()

		                .set_Item()
		            endif
                    
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_UpdateCircleDirAndDistanceOnCast
	System.Void ReadFromDisplayClass(ProjectM.AiMoveSystem_Server/<>c__DisplayClass7_0& displayClass)
		System.Double elapsedTime = displayClass.elapsedTime
		this.elapsedTime = elapsedTime
		Unity.Mathematics.Random random = displayClass.random
		this.random = random
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_UpdateCircleDirAndDistanceOnCast
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_UpdateCircleDirAndDistanceOnCast/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_UpdateCircleDirAndDistanceOnCast
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_UpdateCircleDirAndDistanceOnCast/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.AbilityCastFinishedEvent abilityCastFinishedEvent = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody(abilityCastFinishedEvent) //(AbilityCastFinishedEvent& castFinishedEvent)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_UpdateCircleDirAndDistanceOnCast
	System.Void ScheduleTimeInitialize(ProjectM.AiMoveSystem_Server componentSystem, ProjectM.AiMoveSystem_Server/<>c__DisplayClass7_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AiMoveSystem_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass7_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Dead>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Dead_0 = constant12
		this._ComponentDataFromEntity_Dead_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AiMove_Server> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.AiMove_Server>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_AiMove_Server_1 = constant14
		this._ComponentDataFromEntity_AiMove_Server_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()


