Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.GetOwnerPrimaryAggroTargetOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.GetOwnerPrimaryAggroTargetOnSpawn& getOwnerPrimaryAggroTargetOnSpawn, ProjectM.EntityOwner& entityOwner)
		getOwnerPrimaryAggroTargetOnSpawn.ElapsedTime = constant8

		.RemoveComponent<ProjectM.GetOwnerPrimaryAggroTargetOnSpawn>(entity) //(Entity e)

		System.Boolean boolean = .HasComponent()

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<T> item = .Item

		        Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		        Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		        Unity.Entities.DynamicBuffer`1<T> item4 = .Item

		        ProjectM.AggroUtility.CopyAggro()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.GetOwnerPrimaryAggroTargetOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.GetOwnerPrimaryAggroTargetOnSpawnSystem/<>c__DisplayClass0_0& displayClass)
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		  = displayClass.
		this.deltaTime = constant1
		this.commandBuffer = commandBuffer
		Unity.Entities.BufferFromEntity`1<ProjectM.AggroBuffer> getAggroBuffer = displayClass.getAggroBuffer
		this.getAggroBuffer = getAggroBuffer
		this. = 
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.AggroDamageHistoryBufferElement> getDamageHistoryBuffer = displayClass.getDamageHistoryBuffer
		this.getDamageHistoryBuffer = getDamageHistoryBuffer
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GetOwnerPrimaryAggroTargetOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.GetOwnerPrimaryAggroTargetOnSpawnSystem/<>c__DisplayClass0_0& displayClass)
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		  = this.
		displayClass.deltaTime = constant1
		displayClass.commandBuffer = commandBuffer
		Unity.Entities.BufferFromEntity`1<ProjectM.AggroBuffer> getAggroBuffer = this.getAggroBuffer
		displayClass.getAggroBuffer = getAggroBuffer
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.AggroDamageHistoryBufferElement> getDamageHistoryBuffer = this.getDamageHistoryBuffer
		displayClass.getDamageHistoryBuffer = getDamageHistoryBuffer
		displayClass. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GetOwnerPrimaryAggroTargetOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/Runtime runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime3 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GetOwnerPrimaryAggroTargetOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.GetOwnerPrimaryAggroTargetOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.GetOwnerPrimaryAggroTargetOnSpawn getOwnerPrimaryAggroTargetOnSpawn = .For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GetOwnerPrimaryAggroTargetOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.GetOwnerPrimaryAggroTargetOnSpawnSystem componentSystem, ProjectM.GetOwnerPrimaryAggroTargetOnSpawnSystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(GetOwnerPrimaryAggroTargetOnSpawnSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)

		Unity.Entities.BufferFromEntity`1<ProjectM.AggroBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.AggroBuffer>()
		  = bufferFromEntity.
		this._BufferFromEntity_AggroBuffer_0 = constant11
		this. = 

		Unity.Entities.BufferFromEntity`1<ProjectM.AggroDamageHistoryBufferElement> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.AggroDamageHistoryBufferElement>()
		  = bufferFromEntity2.
		this._BufferFromEntity_AggroDamageHistoryBufferElement_1 = constant13
		this. = 
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GetOwnerPrimaryAggroTargetOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.GetOwnerPrimaryAggroTargetOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000156$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GetOwnerPrimaryAggroTargetOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.GetOwnerPrimaryAggroTargetOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.GetOwnerPrimaryAggroTargetOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.GetOwnerPrimaryAggroTargetOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


