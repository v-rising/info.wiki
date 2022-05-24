Type: <>c__DisplayClass_ServerPopPathBufferJob


	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_ServerPopPathBufferJob
	System.Void OriginalLambdaBody(Unity.Entities.DynamicBuffer`1<ProjectM.Pathfinding.PathBuffer> pathBuffer, Unity.Transforms.Translation& translation, ProjectM.MapCollision& mapCollision, ProjectM.Velocity& velocity)

		ProjectM.AiMoveSystem_Server.ServerPopPathBufferJob()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_ServerPopPathBufferJob
	System.Void ReadFromDisplayClass(ProjectM.AiMoveSystem_Server/<>c__DisplayClass7_0& displayClass)
		this.deltaTime = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_ServerPopPathBufferJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_ServerPopPathBufferJob/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.MapCollision> runtime_mapCollision = runtimes.runtime_mapCollision
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_ServerPopPathBufferJob
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_ServerPopPathBufferJob/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    ProjectM.MapCollision mapCollision = .For(local5) //(Int32 i)

		    ProjectM.Velocity velocity = .For(local5) //(Int32 i)

		    .OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_ServerPopPathBufferJob
	System.Void ScheduleTimeInitialize(ProjectM.AiMoveSystem_Server componentSystem, ProjectM.AiMoveSystem_Server/<>c__DisplayClass7_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AiMoveSystem_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass7_0& displayClass)
		return


