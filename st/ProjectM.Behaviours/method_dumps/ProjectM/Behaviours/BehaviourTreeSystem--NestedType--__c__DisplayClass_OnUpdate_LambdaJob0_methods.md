Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Behaviours.ExternalBehaviourTreeTransitionRequest& request)

		if (constant1 == 0)
		endif
        
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 80 = 80
		Unity.Entities.Entity entity = request.Entity

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean == False)
            goto INSN_180B71EE4
        endif
		Unity.Entities.Entity entity2 = request.Entity

		System.Boolean boolean2 = .HasComponent(entity2) //(Entity entity)

		if (boolean2 != False)
            goto INSN_180B71EE4
        endif

		Unity.Entities.DynamicBuffer`1<T> item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		Unity.Entities.Entity entity3 = request.Entity

		ProjectM.Behaviours.BehaviourTreeInstance item3 = .Item

		ProjectM.Behaviours.BehaviourTree item4 = .Item

		ProjectM.Behaviours.BehaviourTreeBlob value = .Value

		..ctor()

		ProjectM.Behaviours.BehaviourTreeSystemUtility.ExternalTransition()

		.DestroyEntity(entity) //(Entity e)

		INSN_180B71EE4:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Behaviours.BehaviourTreeSystem/<>c__DisplayClass20_0& displayClass)
		EntityCommandBufferSafe destroyTransitionEventCommandBuffer = displayClass.destroyTransitionEventCommandBuffer
		this.destroyTransitionEventCommandBuffer = destroyTransitionEventCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Behaviours.BehaviourTreeSystem/<>c__DisplayClass20_0& displayClass)
		EntityCommandBufferSafe destroyTransitionEventCommandBuffer = this.destroyTransitionEventCommandBuffer
		displayClass.destroyTransitionEventCommandBuffer = destroyTransitionEventCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Behaviours.BehaviourTreeSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Behaviours.BehaviourTreeSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Behaviours.ExternalBehaviourTreeTransitionRequest externalBehaviourTreeTransitionRequest = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Behaviours.BehaviourTreeSystem componentSystem, ProjectM.Behaviours.BehaviourTreeSystem/<>c__DisplayClass20_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(BehaviourTreeSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass20_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_0 = constant17
		this._ComponentDataFromEntity_PrefabGUID_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Dead>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Dead_1 = constant20
		this._ComponentDataFromEntity_Dead_1.m_Cache = m_Cache2

		Unity.Entities.BufferFromEntity`1<Stunlock.Sequencer.BlackboardElement> bufferFromEntity = .GetBufferFromEntity<Stunlock.Sequencer.BlackboardElement>()
		  = bufferFromEntity.
		this._BufferFromEntity_BlackboardElement_2 = constant23
		this. = m_Cache2

		Unity.Entities.BufferFromEntity`1<ProjectM.Behaviours.BehaviourTreeNodeInstanceElement> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.Behaviours.BehaviourTreeNodeInstanceElement>()
		  = bufferFromEntity2.
		this._BufferFromEntity_BehaviourTreeNodeInstanceElement_3 = constant27
		this. = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Behaviours.BehaviourTreeInstance> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.Behaviours.BehaviourTreeInstance>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_BehaviourTreeInstance_4 = constant31
		this._ComponentDataFromEntity_BehaviourTreeInstance_4.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Behaviours.BehaviourTree> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.Behaviours.BehaviourTree>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_BehaviourTree_5 = constant33
		this._ComponentDataFromEntity_BehaviourTree_5.m_Cache = m_Cache4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Behaviours.BehaviourTreeSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Behaviours.RunWithoutJobSystem_0000055E$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Behaviours.BehaviourTreeSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Behaviours.BehaviourTreeSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Behaviours.BehaviourTreeSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


