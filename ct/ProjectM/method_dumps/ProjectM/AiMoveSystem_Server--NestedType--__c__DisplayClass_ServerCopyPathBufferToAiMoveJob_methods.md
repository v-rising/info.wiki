Type: <>c__DisplayClass_ServerCopyPathBufferToAiMoveJob


	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_ServerCopyPathBufferToAiMoveJob
	System.Void OriginalLambdaBody(Unity.Entities.DynamicBuffer`1<ProjectM.Pathfinding.PathBuffer> pathBuffer, ProjectM.AiMove_Shared& aiMoveShared, ProjectM.AiMove_Server& aiMoveServer, ProjectM.MapCollision& mapCollision, Unity.Transforms.Translation& translation)

		ProjectM.AiMoveSystem_Server.ServerCopyPathBufferToAiMoveJob()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_ServerCopyPathBufferToAiMoveJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_ServerCopyPathBufferToAiMoveJob/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.AiMove_Server> runtime_aiMoveServer = runtimes.runtime_aiMoveServer
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_ServerCopyPathBufferToAiMoveJob
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_ServerCopyPathBufferToAiMoveJob/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.AiMove_Shared aiMove_Shared = .For(local5) //(Int32 i)

		    ProjectM.AiMove_Server aiMove_Server = .For(local5) //(Int32 i)

		    ProjectM.MapCollision mapCollision = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    .OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_ServerCopyPathBufferToAiMoveJob
	System.Void ScheduleTimeInitialize(ProjectM.AiMoveSystem_Server componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(AiMoveSystem_Server componentSystem)
		return


