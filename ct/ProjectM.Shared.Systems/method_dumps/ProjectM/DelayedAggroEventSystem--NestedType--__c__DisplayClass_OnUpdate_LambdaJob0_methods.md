Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.DelayedAggroEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.DelayedAggroEvent& evt)

		System.Boolean boolean = .HasComponent()

		if (boolean != False)
		    Unity.Entities.Entity target = evt.Target

		    System.Boolean boolean2 = .HasComponent(target) //(Entity entity)

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<T> item = .Item

		        Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		        ProjectM.AggroUtility.CopyAggro()

		        T item3 = .Item
		          = .
		          = .
		          = .
		          = .

		        T item4 = .Item
		          = .
		          = .
		          = .
		          = .

		        .set_Item()
		    endif
            

		    .DestroyEntity(entity) //(Entity e)
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.DelayedAggroEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.DelayedAggroEventSystem/<>c__DisplayClass4_0& displayClass)
		this.serverTime = constant1
		this.teamChecker = 
		this.teamChecker = 
		this.teamChecker = 
		this.teamChecker = 
		this.teamChecker = 
		this.teamChecker = 
		this.teamChecker = 
		this.teamChecker = 
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DelayedAggroEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.DelayedAggroEventSystem/<>c__DisplayClass4_0& displayClass)
		displayClass.serverTime = constant1
		displayClass.teamChecker = 
		displayClass.teamChecker = 
		displayClass.teamChecker = 
		displayClass.teamChecker = 
		displayClass.teamChecker = 
		displayClass.teamChecker = 
		displayClass.teamChecker = 
		displayClass.teamChecker = 
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DelayedAggroEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.DelayedAggroEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DelayedAggroEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.DelayedAggroEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.DelayedAggroEvent delayedAggroEvent = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DelayedAggroEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.DelayedAggroEventSystem componentSystem, ProjectM.DelayedAggroEventSystem/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(DelayedAggroEventSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_0 = constant13
		this._ComponentDataFromEntity_PrefabGUID_0.m_Cache = m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.AggroBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.AggroBuffer>()
		  = bufferFromEntity.
		this._BufferFromEntity_AggroBuffer_1 = constant16
		this. = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AggroConsumer> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.AggroConsumer>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_AggroConsumer_2 = constant18
		this._ComponentDataFromEntity_AggroConsumer_2.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DelayedAggroEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.DelayedAggroEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_0000001B$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DelayedAggroEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.DelayedAggroEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DelayedAggroEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.DelayedAggroEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


