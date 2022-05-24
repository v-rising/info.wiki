Type: <>c__DisplayClass_PlayImpactOnGameplayEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayImpactOnGameplayEvent
	System.Void OriginalLambdaBody(ProjectM.GameplayEvent& gameplayEvent, ProjectM.EntityOwner& entityOwner)
		ulong local3 = 0
		Unity.Entities.Entity spellSource = gameplayEvent.SpellSource

		System.Boolean boolean = this.HasComponent(spellSource) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item
		    ulong local8 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        T item2 = .Item
		          = .
		          = .

		        Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		        System.Boolean boolean2 = ProjectM.GameplayEventIdMapping.Check()

		        if (boolean2 != False)

		            System.Boolean boolean3 = .TryGetValue()

		            if (boolean3 != False)

		                T item4 = .Item

		                System.Boolean boolean4 = .CheckConditionGroup()

		                if (boolean4 != False)

		                    Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		                    T item6 = .Item
		                      = .
		                      = .

		                    ProjectM.GameplayEventIdMapping.MarkUsed()
		                    ulong local30 = 0
		                    Unity.Entities.Entity target = gameplayEvent.Target

		                    System.Boolean boolean5 = .HasComponent(target) //(Entity entity)

		                    if (boolean5 != False)

		                        T item7 = .Item
		                          = .

		                        T item8 = .Item
		                          = .
		                        Unity.Entities.Entity target2 = gameplayEvent.Target

		                        System.Boolean boolean6 = .HasComponent(target2) //(Entity entity)

		                        if (boolean6 != False)

		                            T item9 = .Item
		                              = .
		                        endif
                                
		                          = .

		                        if (boolean6 != False)
                                    goto INSN_180A9C6E3
                                endif

		                        if (boolean6 != False)
                                    goto INSN_180A9C6E3
                                endif

		                        if (boolean6 != False)
                                    goto INSN_180A9C6E3
                                endif

		                        INSN_180A9C6E3:

		                        if (boolean6 != False)
                                    goto INSN_180A9C707
                                endif

		                        if (boolean6 != False)
                                    goto INSN_180A9C6FD
                                endif

		                        INSN_180A9C6FD:

		                        if (1 == 0)
                                    goto INSN_180A9C833
                                endif

		                        INSN_180A9C707:

		                        Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalize()

		                        Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.LookRotation()

		                        [instruction error - managed method being called is null]
		                          = quaternion.
		                    endif
                            

		                    if (boolean5 == True)
                                goto INSN_180A9C849
                            endif

		                    if (boolean5 != False)
                                goto INSN_180A9C853
                            endif

		                    INSN_180A9C849:

		                    INSN_180A9C853:

		                    System.Boolean boolean7 = .HasComponent()

		                    if (boolean7 == False)
                                goto INSN_180A9C89F
                            endif

		                    T item10 = .Item

		                    INSN_180A9C89F:

		                    if (boolean7 != False)
                                goto INSN_180A9C8B4
                            endif

		                    INSN_180A9C8B4:

		                    if (boolean7 != False)
                                goto INSN_180A9C8C6
                            endif

		                    INSN_180A9C8C6:

		                    if (boolean7 != False)
                                goto INSN_180A9C8D8
                            endif

		                    INSN_180A9C8D8:

		                    if (1 != 0)
                                goto INSN_180A9C928
                            endif

		                    if (1 != 0)
                                goto INSN_180A9C928
                            endif

		                    if (1 != 0)
                                goto INSN_180A9C928
                            endif

		                    if (1 == 0)
                                goto INSN_180A9C8FE
                            endif

		                    INSN_180A9C8FE:

		                    if (1 != 0)
                                goto INSN_180A9C909
                            endif

		                    INSN_180A9C909:

		                    if (1 != 0)
                                goto INSN_180A9C916
                            endif

		                    INSN_180A9C916:

		                    if (1 != 0)
                                goto INSN_180A9C928
                            endif

		                    if (1 != 0)
                                goto INSN_180A9C928
                            endif

		                    if (1 == 0)
                                goto INSN_180A9CA7D
                            endif

		                    INSN_180A9C928:
		                    Unity.Mathematics.Random random = this.random
		                    System.UInt32 local65 = random.state
		                    this.random = local65

		                    Unity.Mathematics.quaternion quaternion2 = Unity.Mathematics.math.mul()

		                    INSN_180A9CA7D:
		                    Unity.Entities.Entity networkedSequence = this.networkedSequence

		                    Unity.Entities.Entity entity = .Instantiate(networkedSequence) //(Entity e)
		                    ulong local74 = 0

		                    [instruction error - managed method being called is null]
		                      = local74.

		                    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                    [instruction error - managed method being called is null]

		                    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                    [instruction error - managed method being called is null]

		                    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                    [instruction error - managed method being called is null]

		                    if (local30 == 0)
                                goto INSN_180A9CDE6
                            endif

		                    System.Boolean boolean8 = .HasComponent(entity) //(Entity entity)

		                    if (boolean8 == False)
                                goto INSN_180A9CDE6
                            endif

		                    Unity.Entities.DynamicBuffer`1<T> item11 = .Item
		                    ulong local82 = 0

		                    System.Int32 length2 = .Length

		                    if (length2 <= 0)
                                goto INSN_180A9CDE6
                            endif

		                    ProjectM.Sequencer.ImpactMaterialMappingBuffer item12 = .Item

		                    if (item12 != local30)
                                goto INSN_180A9CDCC
                            endif
		                    Unity.Entities.Entity networkedSequence2 = this.networkedSequence

		                    Unity.Entities.Entity entity2 = .Instantiate(networkedSequence2) //(Entity e)
		                    ulong local88 = 0

		                    ProjectM.Sequencer.ImpactMaterialMappingBuffer item13 = .Item

		                    [instruction error - managed method being called is null]
		                      = item13.

		                    .AssertEntitySpawnedWithinECB(entity2) //(Entity entity)

		                    [instruction error - managed method being called is null]

		                    .AssertEntitySpawnedWithinECB(entity2) //(Entity entity)

		                    [instruction error - managed method being called is null]

		                    .AssertEntitySpawnedWithinECB(entity2) //(Entity entity)

		                    [instruction error - managed method being called is null]

		                    INSN_180A9CDCC:
		                    local82 += 1

		                    System.Int32 length3 = .Length

		                    INSN_180A9CDE6:
		                endif
                        
		            endif
                    
		            local8 += 1

		            System.Int32 length4 = .Length
		        endif
                
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayImpactOnGameplayEvent
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		Unity.Entities.BufferFromEntity`1<ProjectM.PlayImpactOnGameplayEvent> getPlayImpactEvents = displayClass.getPlayImpactEvents
		System.Double serverTime = displayClass.serverTime
		  = displayClass.
		this.serverTime = serverTime
		this.getPlayImpactEvents = getPlayImpactEvents
		this. = 
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayEventIdMapping> getEventIdMappings = displayClass.getEventIdMappings
		this.getEventIdMappings = getEventIdMappings
		this. = 
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		Unity.Mathematics.Random random = displayClass.random
		  = displayClass.
		this.random = random
		Unity.Entities.Entity networkedSequence = displayClass.networkedSequence
		this.spawnCommandBuffer = spawnCommandBuffer
		this.networkedSequence = networkedSequence
		Unity.Entities.BufferFromEntity`1<ProjectM.Sequencer.ImpactMaterialMappingBuffer> getImpactTargetMapping = displayClass.getImpactTargetMapping
		this.getImpactTargetMapping = getImpactTargetMapping
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayImpactOnGameplayEvent
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		System.Double serverTime = this.serverTime
		  = this.
		displayClass.serverTime = serverTime
		displayClass.getPlayImpactEvents = constant1
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayEventIdMapping> getEventIdMappings = this.getEventIdMappings
		displayClass.getEventIdMappings = getEventIdMappings
		displayClass. = 
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.prefabLookupMap = prefabLookupMap
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		Unity.Mathematics.Random random = this.random
		  = this.
		displayClass.random = random
		Unity.Entities.Entity networkedSequence = this.networkedSequence
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		displayClass.networkedSequence = networkedSequence
		Unity.Entities.BufferFromEntity`1<ProjectM.Sequencer.ImpactMaterialMappingBuffer> getImpactTargetMapping = this.getImpactTargetMapping
		displayClass.getImpactTargetMapping = getImpactTargetMapping
		displayClass. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayImpactOnGameplayEvent
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayImpactOnGameplayEvent/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayImpactOnGameplayEvent
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayImpactOnGameplayEvent/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.GameplayEvent gameplayEvent = runtimes.For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayImpactOnGameplayEvent
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem componentSystem, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(HandleGameplayEventsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass21_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Sequencer.ImpactMaterial> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Sequencer.ImpactMaterial>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_ImpactMaterial_0 = constant14
		this._ComponentDataFromEntity_ImpactMaterial_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Translation_1 = constant18
		this._ComponentDataFromEntity_Translation_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity3 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_Rotation_2 = constant20
		this._ComponentDataFromEntity_Rotation_2.m_Cache = m_Cache3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayImpactOnGameplayEvent
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		if (constant1 == 0)
		endif
        

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayImpactOnGameplayEvent/ProjectM.Gameplay.Systems.RunWithoutJobSystem_00001364$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayImpactOnGameplayEvent
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayImpactOnGameplayEvent <>c__DisplayClass_PlayImpactOnGameplayEvent = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayImpactOnGameplayEvent>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayImpactOnGameplayEvent>()
		return


