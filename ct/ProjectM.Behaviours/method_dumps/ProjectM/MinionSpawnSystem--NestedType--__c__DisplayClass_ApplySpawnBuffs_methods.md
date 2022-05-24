Type: <>c__DisplayClass_ApplySpawnBuffs


	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_ApplySpawnBuffs
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Minion& minion, ProjectM.EntityOwner& entityOwner, ProjectM.EntityCreator& entityCreator)
		ulong local5 = 0
		Unity.Entities.Entity spawnBuffsEntity = minion.SpawnBuffsEntity

		System.Boolean boolean = this.HasComponent(spawnBuffsEntity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<T> item = this.Item
		    ulong local10 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        T item2 = .Item
		          = .

		        Unity.Entities.Entity item3 = local13.Item
		        ulong local17 = 0

		        [instruction error - managed method being called is null]

		        if (constant25 != 0)

		            if (constant25 != 0)

		                if (constant25 == 1)
		                else
		                else
		                endif
                        
		                ulong local19 = 0
		                  = local17.
		                System.Int32 2 = 2

		                System.Boolean boolean2 = ProjectM.BuffUtility.TrySpawnBuff()

		                if (boolean2 == False)
                            goto INSN_181AD559E
                        endif
		                ulong local22 = 0

		                [instruction error - managed method being called is null]

		                if ( == 0)
                            goto INSN_181AD54E4
                        endif

		                if ( == 0)
                            goto INSN_181AD54DE
                        endif

		                if ( != 1)
                            goto INSN_181AD54E7
                        endif

		                INSN_181AD54DE:

		                INSN_181AD54E4:

		                INSN_181AD54E7:
		                local22 += 448

		                System.Boolean boolean3 = local22.HasComponent(item3) //(Entity entity)

		                if (boolean3 != False)
                            goto INSN_181AD554E
                        endif

		                .AssertEntitySpawnedWithinECB(item3) //(Entity entity)

		                [instruction error - managed method being called is null]

		                INSN_181AD554E:

		                .AssertEntitySpawnedWithinECB(item3) //(Entity entity)

		                [instruction error - managed method being called is null]
		                local10 += 1

		                System.Int32 length2 = .Length

		                INSN_181AD559E:
		            endif
                    
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_ApplySpawnBuffs
	System.Void ReadFromDisplayClass(ProjectM.MinionSpawnSystem/<>c__DisplayClass4_0& displayClass)
		Unity.Entities.BufferFromEntity`1<ProjectM.SpawnMinionOnGameplayEventSpawnBuffElement> getSpawnMinionOnGameplayEventSpawnBuffElement = displayClass.getSpawnMinionOnGameplayEventSpawnBuffElement
		  = displayClass.
		this.getSpawnMinionOnGameplayEventSpawnBuffElement = getSpawnMinionOnGameplayEventSpawnBuffElement
		this. = 
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		System.Int64 local5 = 2
		this.getBuffComponentFuncs = spawnCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = spawnCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = spawnCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = spawnCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = spawnCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = spawnCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = spawnCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = spawnCommandBuffer
		this.getBuffComponentFuncs = local5
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_ApplySpawnBuffs
	System.Void WriteToDisplayClass(ProjectM.MinionSpawnSystem/<>c__DisplayClass4_0& displayClass)
		  = this.
		displayClass.getSpawnMinionOnGameplayEventSpawnBuffElement = constant1
		displayClass. = 
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.prefabLookupMap = prefabLookupMap
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		System.Int64 local4 = 2
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		displayClass.getBuffComponentFuncs = spawnCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = spawnCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = spawnCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = spawnCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = spawnCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = spawnCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = spawnCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = spawnCommandBuffer
		displayClass.getBuffComponentFuncs = local4
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_ApplySpawnBuffs
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_ApplySpawnBuffs/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.EntityOwner> runtime_entityOwner = runtimes.runtime_entityOwner
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_ApplySpawnBuffs
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_ApplySpawnBuffs/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Minion minion = .For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)

		    ProjectM.EntityCreator entityCreator = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_ApplySpawnBuffs
	System.Void ScheduleTimeInitialize(ProjectM.MinionSpawnSystem componentSystem, ProjectM.MinionSpawnSystem/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(MinionSpawnSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpellTarget> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.SpellTarget>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_SpellTarget_0 = constant10
		this._ComponentDataFromEntity_SpellTarget_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_ApplySpawnBuffs
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_ApplySpawnBuffs/ProjectM.RunWithoutJobSystem_00000183$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_ApplySpawnBuffs
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_ApplySpawnBuffs <>c__DisplayClass_ApplySpawnBuffs = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_ApplySpawnBuffs>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_ApplySpawnBuffs>()
		return


