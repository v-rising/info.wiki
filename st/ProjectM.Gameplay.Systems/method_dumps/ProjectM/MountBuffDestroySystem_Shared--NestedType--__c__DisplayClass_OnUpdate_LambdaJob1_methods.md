Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.MountBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(ProjectM.MountBuff& mountBuff, ProjectM.Buff& buff)
		ulong local3 = 0

		if (constant7 != local3)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    T item2 = .Item
		      = .
		      = .

		    System.Boolean boolean = .RemoveModification()

		    .set_Item()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.MountBuffDestroySystem_Shared/<>c__DisplayClass2_0& displayClass)



	Generated Pseudocode:

	Declaring Type: ProjectM.MountBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.MountBuffDestroySystem_Shared/<>c__DisplayClass2_0& displayClass)



	Generated Pseudocode:

	Declaring Type: ProjectM.MountBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.MountBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.MountBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.MountBuff mountBuff = runtimes.For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.MountBuffDestroySystem_Shared componentSystem, ProjectM.MountBuffDestroySystem_Shared/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(MountBuffDestroySystem_Shared componentSystem)

		Unity.Entities.BufferFromEntity`1<ProjectM.BoolModificationBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.BoolModificationBuffer>()
		  = bufferFromEntity.
		this._BufferFromEntity_BoolModificationBuffer_0 = constant11
		this. = 

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.JumpFromCliffs> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.JumpFromCliffs>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_JumpFromCliffs_1 = constant13
		this._ComponentDataFromEntity_JumpFromCliffs_1.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MountBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.MountBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/ProjectM.RunWithoutJobSystem_00000BAB$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.MountBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.MountBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.MountBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


