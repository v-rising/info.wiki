Type: <>c__DisplayClass_OnUpdate_LambdaJob9


	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob9
	System.Void OriginalLambdaBody(ProjectM.MovePatrolState& movePatrolState, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation, Unity.Entities.DynamicBuffer`1<ProjectM.FormationOffsetBuffer>& offsets)
		ulong local5 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		    local5 += 1

		    System.Int32 length2 = .Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob9
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob9/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Rotation> runtime_rotation = runtimes.runtime_rotation
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob9
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob9/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.MovePatrolState movePatrolState = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    .OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob9
	System.Void ScheduleTimeInitialize(ProjectM.ShowAiSystem componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(ShowAiSystem componentSystem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob9
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob9 <>c__DisplayClass_OnUpdate_LambdaJob9 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob9>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob9>()
		return


