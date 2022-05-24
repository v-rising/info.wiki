Type: <>c__DisplayClass_WriteInterpolationData


	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_WriteInterpolationData
	System.Void OriginalLambdaBody(ProjectM.Network.NetworkInterpolated_Shared& networkInterpolated, ProjectM.AiMove_Server& aiMoveServer, ProjectM.Behaviours.BehaviourTreeState& state)

		if (aiMoveServer.TargettingMode != constant1)
		    ulong local4 = 0
		    networkInterpolated.Simulate = local4
		    return
		endif
        
		System.Boolean local5 = constant2 == 2
		networkInterpolated.Simulate = local5
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_WriteInterpolationData
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_WriteInterpolationData/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_WriteInterpolationData
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_WriteInterpolationData/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Network.NetworkInterpolated_Shared networkInterpolated_Shared = runtimes.For(local5) //(Int32 i)

		    ProjectM.AiMove_Server aiMove_Server = .For(local5) //(Int32 i)

		    ProjectM.Behaviours.BehaviourTreeState behaviourTreeState = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody(networkInterpolated_Shared, aiMove_Server, behaviourTreeState) //(NetworkInterpolated_Shared& networkInterpolated, AiMove_Server& aiMoveServer, BehaviourTreeState& state)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_WriteInterpolationData
	System.Void ScheduleTimeInitialize(ProjectM.AiMoveSystem_Server componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(AiMoveSystem_Server componentSystem)
		return


