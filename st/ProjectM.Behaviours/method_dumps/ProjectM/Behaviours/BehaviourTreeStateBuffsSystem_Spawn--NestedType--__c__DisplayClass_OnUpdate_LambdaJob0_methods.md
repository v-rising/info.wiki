Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_Spawn/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.Behaviours.BehaviourTreeStateChangedEvent& evt)

		System.Boolean boolean = .HasComponent()

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		    ulong local6 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        ProjectM.Behaviours.BehaviourTreeStateBuffsBuffer item3 = .Item

		        if (evt.NewState != item3)
		            ulong local9 = 0

		            System.Int32 length2 = .Length

		            if (length2 > 0)

		                ProjectM.Behaviours.BehaviourTreeStateActiveBuffsBuffer item4 = .Item

		                System.Boolean boolean2 = .HasComponent()

		                if (boolean2 != False)

		                    ProjectM.PrefabGUID item5 = .Item
		                    ProjectM.PrefabGUID local15 = item3.BuffGuid
		                    System.Int32 local16 = item5.GuidHash

		                    [instruction error - managed method being called is null]

		                    if (item5 != 0)
                                goto INSN_180B722FA
                            endif
		                endif
                        
		                local9 += 1

		                System.Int32 length3 = .Length
		            endif
                    
		            ProjectM.PrefabGUID local18 = item3.BuffGuid

		            Unity.Entities.Entity item6 = this.Item
		            ulong local21 = 0
		            System.Int32 2 = 2

		            System.Boolean boolean3 = ProjectM.BuffUtility.TrySpawnBuff()

		            if (boolean3 == False)
                        goto INSN_180B722FA
                    endif

		            .AddComponent<ProjectM.Behaviours.RegisterBehaviourTreeStateBuff>()
		        endif
                
		        local6 += 1

		        System.Int32 length4 = .Length
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_Spawn/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_Spawn/<>c__DisplayClass3_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		EntityCommandBufferSafe destroyCommandBuffer = displayClass.destroyCommandBuffer
		this.destroyCommandBuffer = destroyCommandBuffer
		System.Int64 local5 = 2
		this.getBuffComponentsFuncs = destroyCommandBuffer
		this.getBuffComponentsFuncs = 
		this.getBuffComponentsFuncs = destroyCommandBuffer
		this.getBuffComponentsFuncs = 
		this.getBuffComponentsFuncs = destroyCommandBuffer
		this.getBuffComponentsFuncs = 
		this.getBuffComponentsFuncs = destroyCommandBuffer
		this.getBuffComponentsFuncs = 
		this.getBuffComponentsFuncs = destroyCommandBuffer
		this.getBuffComponentsFuncs = 
		this.getBuffComponentsFuncs = destroyCommandBuffer
		this.getBuffComponentsFuncs = 
		this.getBuffComponentsFuncs = destroyCommandBuffer
		this.getBuffComponentsFuncs = 
		this.getBuffComponentsFuncs = destroyCommandBuffer
		this.getBuffComponentsFuncs = local5
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_Spawn/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_Spawn/<>c__DisplayClass3_0& displayClass)
		displayClass.prefabLookupMap = constant1
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		EntityCommandBufferSafe destroyCommandBuffer = this.destroyCommandBuffer
		System.Int64 local4 = 2
		displayClass.destroyCommandBuffer = destroyCommandBuffer
		displayClass.getBuffComponentsFuncs = destroyCommandBuffer
		displayClass.getBuffComponentsFuncs = 
		displayClass.getBuffComponentsFuncs = destroyCommandBuffer
		displayClass.getBuffComponentsFuncs = 
		displayClass.getBuffComponentsFuncs = destroyCommandBuffer
		displayClass.getBuffComponentsFuncs = 
		displayClass.getBuffComponentsFuncs = destroyCommandBuffer
		displayClass.getBuffComponentsFuncs = 
		displayClass.getBuffComponentsFuncs = destroyCommandBuffer
		displayClass.getBuffComponentsFuncs = 
		displayClass.getBuffComponentsFuncs = destroyCommandBuffer
		displayClass.getBuffComponentsFuncs = 
		displayClass.getBuffComponentsFuncs = destroyCommandBuffer
		displayClass.getBuffComponentsFuncs = 
		displayClass.getBuffComponentsFuncs = destroyCommandBuffer
		displayClass.getBuffComponentsFuncs = local4
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_Spawn/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_Spawn/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_Spawn/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_Spawn/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Behaviours.BehaviourTreeStateChangedEvent behaviourTreeStateChangedEvent = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_Spawn/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_Spawn componentSystem, ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_Spawn/<>c__DisplayClass3_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(BehaviourTreeStateBuffsSystem_Spawn componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass3_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_0 = constant13
		this._ComponentDataFromEntity_PrefabGUID_0.m_Cache = m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.Behaviours.BehaviourTreeStateBuffsBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.Behaviours.BehaviourTreeStateBuffsBuffer>()
		  = bufferFromEntity.
		this._BufferFromEntity_BehaviourTreeStateBuffsBuffer_1 = constant16
		this. = m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.Behaviours.BehaviourTreeStateActiveBuffsBuffer> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.Behaviours.BehaviourTreeStateActiveBuffsBuffer>()
		  = bufferFromEntity2.
		this._BufferFromEntity_BehaviourTreeStateActiveBuffsBuffer_2 = constant18
		this. = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_Spawn/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_Spawn/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Behaviours.RunWithoutJobSystem_000004FB$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_Spawn/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_Spawn/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_Spawn/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_Spawn/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


