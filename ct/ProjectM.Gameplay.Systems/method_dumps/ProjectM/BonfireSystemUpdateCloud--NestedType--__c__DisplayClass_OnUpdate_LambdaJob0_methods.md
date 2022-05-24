Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.BonfireSystemUpdateCloud/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.CloudCookie& cloud, ProjectM.Bonfire& bonfire)
		System.Single strength = bonfire.Strength
		cloud.Alpha = strength
		System.Single endScale = bonfire.EndScale
		System.Single local5 = endScale * bonfire.Strength
		cloud.Scale = local5
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BonfireSystemUpdateCloud/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.BonfireSystemUpdateCloud/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BonfireSystemUpdateCloud/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.BonfireSystemUpdateCloud/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.CloudCookie cloudCookie = runtimes.For(local5) //(Int32 i)

		    ProjectM.Bonfire bonfire = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody(cloudCookie, bonfire) //(CloudCookie& cloud, Bonfire& bonfire)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BonfireSystemUpdateCloud/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.BonfireSystemUpdateCloud componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(BonfireSystemUpdateCloud componentSystem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BonfireSystemUpdateCloud/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.BonfireSystemUpdateCloud/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000302$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BonfireSystemUpdateCloud/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.BonfireSystemUpdateCloud/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.BonfireSystemUpdateCloud/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.BonfireSystemUpdateCloud/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


