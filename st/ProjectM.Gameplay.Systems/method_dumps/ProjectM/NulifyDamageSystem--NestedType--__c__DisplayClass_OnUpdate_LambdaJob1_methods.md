Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.NulifyDamageSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(ProjectM.StatChangeEvent& statChangeEvent)
		ulong local2 = 0

		if (statChangeEvent.StatType == local2)
		    System.Single change = statChangeEvent.Change
		    ulong local4 = 0

		    if (change < local4)
		        System.Int32 16 = 16

		        System.Boolean boolean = statChangeEvent.HasFlag(16) //(StatChangeFlag flag)

		        if (boolean == False)
		            Unity.Entities.Entity entity = statChangeEvent.Entity

		            System.Boolean boolean2 = this.ContainsKey(entity) //(TKey key)

		            if (boolean2 != False)

		                TValue item = .Item
		                Unity.Mathematics.Random random = this.random
		                System.UInt32 local12 = random.state
		                Unity.Entities.Entity entity2 = statChangeEvent.Entity
		                this.random = local12

		                System.Boolean boolean3 = .HasComponent(entity2) //(Entity entity)

		                if (boolean3 != False)

		                    T item2 = .Item
		                endif
                        

		                System.Boolean boolean4 = .TryGetValue()

		                if (boolean4 != False)
                            goto INSN_1806951EF
                        endif

		                UnityEngine.Debug.LogError("NulifyDamageSystem - Failed to find empowered buff") //(Object message)

		                INSN_1806951EF:
		                System.Single local20 =  * statChangeEvent.Change
		                EntityCommandBufferSafe destroyCommandBuffer = this.destroyCommandBuffer
		                statChangeEvent.Change = local20
		                Unity.Entities.Entity entity3 = statChangeEvent.Entity
		                EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		                ulong local24 = 0
		                System.Int32 2 = 2

		                System.Boolean boolean5 = ProjectM.BuffUtility.TrySpawnBuff()

		                if (boolean5 != False)
                            goto INSN_18069529A
                        endif

		                UnityEngine.Debug.LogError("NulifyDamageSystem - Failed to spawn buff") //(Object message)
		            endif
                    
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.NulifyDamageSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.NulifyDamageSystem/<>c__DisplayClass5_0& displayClass)
		Unity.Mathematics.Random random = displayClass.random
		Unity.Entities.LookupCache m_Cache = displayClass.getBlood.m_Cache
		this.random = random
		this.nulifyAndEmpowerOwners = constant1
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Blood> getBlood = displayClass.getBlood
		this.getBlood = getBlood
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.getBlood.m_Cache = m_Cache
		this.prefabLookupMap = prefabLookupMap
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		EntityCommandBufferSafe destroyCommandBuffer = displayClass.destroyCommandBuffer
		this.destroyCommandBuffer = destroyCommandBuffer
		System.Int64 local8 = 2
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = m_Cache
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = m_Cache
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = m_Cache
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = m_Cache
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = m_Cache
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = m_Cache
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = m_Cache
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = local8
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.NulifyDamageSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.NulifyDamageSystem/<>c__DisplayClass5_0& displayClass)
		Unity.Mathematics.Random random = this.random
		Unity.Entities.LookupCache m_Cache = this.getBlood.m_Cache
		displayClass.random = random
		displayClass.nulifyAndEmpowerOwners = constant1
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Blood> getBlood = this.getBlood
		displayClass.getBlood = getBlood
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.getBlood.m_Cache = m_Cache
		displayClass.prefabLookupMap = prefabLookupMap
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		EntityCommandBufferSafe destroyCommandBuffer = this.destroyCommandBuffer
		System.Int64 local8 = 2
		displayClass.destroyCommandBuffer = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = m_Cache
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = m_Cache
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = m_Cache
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = m_Cache
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = m_Cache
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = m_Cache
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = m_Cache
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = local8
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.NulifyDamageSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.NulifyDamageSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.NulifyDamageSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.NulifyDamageSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.StatChangeEvent statChangeEvent = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.NulifyDamageSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.NulifyDamageSystem componentSystem, ProjectM.NulifyDamageSystem/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(NulifyDamageSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.NulifyDamageSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.NulifyDamageSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/ProjectM.RunWithoutJobSystem_00000C05$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.NulifyDamageSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.NulifyDamageSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.NulifyDamageSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.NulifyDamageSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


