Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.AiDamageTakenEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(ProjectM.StatChangeEvent& statChangeEvent)
		Unity.Entities.Entity entity = statChangeEvent.Entity

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    if (statChangeEvent.StatType == 0)
		        System.Single change = statChangeEvent.Change
		        ulong local6 = 0

		        if (change < local6)
		            Unity.Entities.EntityArchetype eventArchetype = this.eventArchetype

		            Unity.Entities.Entity entity2 = this.CreateEntity(eventArchetype) //(EntityArchetype archetype)
		            System.Single change2 = statChangeEvent.Change
		            Unity.Entities.Entity entity3 = statChangeEvent.Entity
		            Unity.Entities.Entity source = statChangeEvent.Source

		            System.Boolean boolean2 = .HasComponent(source) //(Entity entity)

		            if (boolean2 != False)

		                T item = .Item
		                  = .
		            else
		                Unity.Entities.Entity source2 = statChangeEvent.Source
		            endif
                    

		            this.AssertEntitySpawnedWithinECB(entity2) //(Entity entity)

		            [instruction error - managed method being called is null]
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiDamageTakenEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.AiDamageTakenEventSystem/<>c__DisplayClass4_0& displayClass)
		Unity.Entities.EntityArchetype eventArchetype = displayClass.eventArchetype
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.eventArchetype = eventArchetype
		this.serverTime = constant1
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiDamageTakenEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.AiDamageTakenEventSystem/<>c__DisplayClass4_0& displayClass)
		Unity.Entities.EntityArchetype eventArchetype = this.eventArchetype
		displayClass.eventArchetype = eventArchetype
		System.Double serverTime = this.serverTime
		displayClass.serverTime = serverTime
		displayClass.commandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiDamageTakenEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.AiDamageTakenEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiDamageTakenEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AiDamageTakenEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.StatChangeEvent statChangeEvent = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiDamageTakenEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.AiDamageTakenEventSystem componentSystem, ProjectM.AiDamageTakenEventSystem/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AiDamageTakenEventSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Mountable> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Mountable>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Mountable_0 = constant13
		this._ComponentDataFromEntity_Mountable_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityCreator> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.EntityCreator>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_EntityCreator_1 = constant15
		this._ComponentDataFromEntity_EntityCreator_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AiDamageTakenEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AiDamageTakenEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/ProjectM.RunWithoutJobSystem_0000003B$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiDamageTakenEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AiDamageTakenEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AiDamageTakenEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AiDamageTakenEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


