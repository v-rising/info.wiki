Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsTravelDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.JumpFromCliffsTravelBuff& jumpFromCliffsTravelBuff, ProjectM.Buff& buff)

		T item = .Item
		  = .
		  = .

		this.set_Item()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsTravelDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.JumpFromCliffsTravelDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsTravelDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.JumpFromCliffsTravelDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.JumpFromCliffsTravelBuff jumpFromCliffsTravelBuff = .For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsTravelDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.JumpFromCliffsTravelDestroySystem componentSystem)

		.ScheduleTimeInitialize(componentSystem) //(JumpFromCliffsTravelDestroySystem componentSystem)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.JumpFromCliffs> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.JumpFromCliffs>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_JumpFromCliffs_0 = constant9
		this. = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsTravelDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.JumpFromCliffsTravelDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_0000008A$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsTravelDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.JumpFromCliffsTravelDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.JumpFromCliffsTravelDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.JumpFromCliffsTravelDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


