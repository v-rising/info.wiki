Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.KillAllMinionsEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.KillAllMinionsEvent& evt)
		ulong local2 = 0
		ulong local3 = 0

		Unity.Entities.DynamicBuffer`1<T> item = .Item

		System.Int32 length = .Length

		if (length > 0)

		    ProjectM.MinionBuffer item2 = .Item

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        T item3 = .Item

		        if (evt.IsWounded != local3)
		              = .

		            if (item3 == 0)
                        goto INSN_181AD9848
                    endif
		        endif
                

		        if (constant31 == 0)
                    goto INSN_181AD9848
                endif

		        if (constant31 == 0)
                    goto INSN_181AD9830
                endif

		        if (constant31 == 0)
                    goto INSN_181AD9813
                endif

		        if (constant31 == 1)
                    goto INSN_181AD977E
                endif

		        System.String string = System.String.Format()
		        ulong local12 = 0

		        UnityEngine.Debug.LogError(string) //(Object message)

		        INSN_181AD977E:

		        Unity.Entities.Entity item4 = .Item
		        EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		        ulong local15 = 0
		        EntityCommandBufferSafe destroyCommandBuffer = this.destroyCommandBuffer
		        System.Int32 2 = 2

		        System.Boolean boolean2 = ProjectM.BuffUtility.TrySpawnBuff()

		        if (boolean2 != False)
                    goto INSN_181AD9848
                endif

		        UnityEngine.Debug.LogError("Failed to apply buff to minion when handling master death") //(Object message)

		        INSN_181AD9813:

		        ProjectM.Shared.DestroyUtility.Destroy()

		        INSN_181AD9830:

		        Unity.Entities.Entity entity = ProjectM.KillUtility.Kill()
		    endif
            
		    local3 += 1

		    System.Int32 length2 = .Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.KillAllMinionsEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.KillAllMinionsEventSystem/<>c__DisplayClass6_0& displayClass)
		EntityCommandBufferSafe postUpdateCommandBuffer = displayClass.postUpdateCommandBuffer
		this.postUpdateCommandBuffer = postUpdateCommandBuffer
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		EntityCommandBufferSafe destroyCommandBuffer = displayClass.destroyCommandBuffer
		this.destroyCommandBuffer = destroyCommandBuffer
		System.Int64 local6 = 2
		this.buffGetComponentFuncs = destroyCommandBuffer
		this.buffGetComponentFuncs = 
		this.buffGetComponentFuncs = destroyCommandBuffer
		this.buffGetComponentFuncs = 
		this.buffGetComponentFuncs = destroyCommandBuffer
		this.buffGetComponentFuncs = 
		this.buffGetComponentFuncs = destroyCommandBuffer
		this.buffGetComponentFuncs = 
		this.buffGetComponentFuncs = destroyCommandBuffer
		this.buffGetComponentFuncs = 
		this.buffGetComponentFuncs = destroyCommandBuffer
		this.buffGetComponentFuncs = 
		this.buffGetComponentFuncs = destroyCommandBuffer
		this.buffGetComponentFuncs = 
		this.buffGetComponentFuncs = destroyCommandBuffer
		this.buffGetComponentFuncs = local6
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.KillAllMinionsEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.KillAllMinionsEventSystem/<>c__DisplayClass6_0& displayClass)
		displayClass.postUpdateCommandBuffer = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.prefabLookupMap = prefabLookupMap
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		EntityCommandBufferSafe destroyCommandBuffer = this.destroyCommandBuffer
		System.Int64 local5 = 2
		displayClass.destroyCommandBuffer = destroyCommandBuffer
		displayClass.buffGetComponentFuncs = destroyCommandBuffer
		displayClass.buffGetComponentFuncs = 
		displayClass.buffGetComponentFuncs = destroyCommandBuffer
		displayClass.buffGetComponentFuncs = 
		displayClass.buffGetComponentFuncs = destroyCommandBuffer
		displayClass.buffGetComponentFuncs = 
		displayClass.buffGetComponentFuncs = destroyCommandBuffer
		displayClass.buffGetComponentFuncs = 
		displayClass.buffGetComponentFuncs = destroyCommandBuffer
		displayClass.buffGetComponentFuncs = 
		displayClass.buffGetComponentFuncs = destroyCommandBuffer
		displayClass.buffGetComponentFuncs = 
		displayClass.buffGetComponentFuncs = destroyCommandBuffer
		displayClass.buffGetComponentFuncs = 
		displayClass.buffGetComponentFuncs = destroyCommandBuffer
		displayClass.buffGetComponentFuncs = local5
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.KillAllMinionsEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = runtime

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.KillAllMinionsEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.KillAllMinionsEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.KillAllMinionsEvent killAllMinionsEvent = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.KillAllMinionsEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.KillAllMinionsEventSystem componentSystem, ProjectM.KillAllMinionsEventSystem/<>c__DisplayClass6_0& displayClass)

		if (constant6 == 0)
		endif
        

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass6_0& displayClass)

		Unity.Entities.BufferFromEntity`1<ProjectM.MinionBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.MinionBuffer>()
		  = bufferFromEntity.
		this._BufferFromEntity_MinionBuffer_0 = constant18
		this. = 

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Translation_1 = constant22
		this._ComponentDataFromEntity_Translation_1.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Minion> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Minion>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Minion_2 = constant25
		this._ComponentDataFromEntity_Minion_2.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.KillAllMinionsEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.KillAllMinionsEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_000001F5$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.KillAllMinionsEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		if (constant1 == 0)
		endif
        

		ProjectM.KillAllMinionsEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.KillAllMinionsEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.KillAllMinionsEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


