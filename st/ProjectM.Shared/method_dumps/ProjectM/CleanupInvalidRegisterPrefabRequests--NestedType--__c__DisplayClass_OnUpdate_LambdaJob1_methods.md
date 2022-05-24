Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.CleanupInvalidRegisterPrefabRequests/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.EntityNameCollectionBuffer>& entities)

		if (constant1 == 0)
		endif
        
		ulong local3 = 0

		System.Int32 length = entities.Length

		if (length <= 0)
            goto INSN_18078DA05
        endif

		T item = .Item
		ulong local6 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (item == 0)
            goto INSN_18078D9F0
        endif

		entities.RemoveAtSwapBack(local3) //(Int32 index)

		INSN_18078D9F0:
		local3 += 1

		System.Int32 length2 = entities.Length

		INSN_18078DA05:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CleanupInvalidRegisterPrefabRequests/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.CleanupInvalidRegisterPrefabRequests/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CleanupInvalidRegisterPrefabRequests/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.CleanupInvalidRegisterPrefabRequests/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CleanupInvalidRegisterPrefabRequests/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.CleanupInvalidRegisterPrefabRequests componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(CleanupInvalidRegisterPrefabRequests componentSystem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CleanupInvalidRegisterPrefabRequests/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CleanupInvalidRegisterPrefabRequests/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/ProjectM.RunWithoutJobSystem_00000BB5$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CleanupInvalidRegisterPrefabRequests/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CleanupInvalidRegisterPrefabRequests/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.CleanupInvalidRegisterPrefabRequests/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.CleanupInvalidRegisterPrefabRequests/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


