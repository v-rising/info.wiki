Type: <>c__DisplayClass_AiMove_RotateTowardsMouse


	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_AiMove_RotateTowardsMouse
	System.Void OriginalLambdaBody(ProjectM.TargetDirection& targetDirection, Unity.Entities.DynamicBuffer`1<ProjectM.BoolModificationBuffer>& rotateTowardsMouseModifications, ProjectM.AiMove_Server& aiMoveServer)

		if (aiMoveServer.MovePattern != constant1)
		else
		    ulong local5 = 0

		    if (aiMoveServer.CircleLookAtTarget != local5)
		        System.Boolean local6 = aiMoveServer.IsSeekingGoalPosition == local5
		    endif
            
		endif
        

		.Set()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_AiMove_RotateTowardsMouse
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_AiMove_RotateTowardsMouse/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_AiMove_RotateTowardsMouse
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_AiMove_RotateTowardsMouse/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.TargetDirection targetDirection = runtimes.For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.AiMove_Server aiMove_Server = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_AiMove_RotateTowardsMouse
	System.Void ScheduleTimeInitialize(ProjectM.AiMoveSystem_Server componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(AiMoveSystem_Server componentSystem)
		return


