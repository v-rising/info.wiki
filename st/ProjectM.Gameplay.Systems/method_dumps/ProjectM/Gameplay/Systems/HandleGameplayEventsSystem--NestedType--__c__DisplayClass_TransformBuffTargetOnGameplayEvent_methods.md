Type: <>c__DisplayClass_TransformBuffTargetOnGameplayEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TransformBuffTargetOnGameplayEvent
	System.Void OriginalLambdaBody(ProjectM.GameplayEvent& gameplayEvent, ProjectM.EntityOwner& entityOwner)
		Unity.Entities.Entity spellSource = gameplayEvent.SpellSource
		ulong local4 = 0

		System.Boolean boolean = .HasComponent(spellSource) //(Entity entity)

		if (boolean != False)
		    Unity.Entities.Entity spellSource2 = gameplayEvent.SpellSource

		    System.Boolean boolean2 = this.HasComponent(spellSource2) //(Entity entity)

		    if (boolean2 != False)

		        T item = this.Item

		        T item2 = this.Item
		          = .

		        T item3 = .Item
		        ulong local13 = 0

		        Unity.Entities.DynamicBuffer`1<T> item4 = .Item
		        ulong local15 = 0

		        System.Int32 length = .Length

		        if (length > 0)

		            Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		            T item6 = .Item
		              = .

		            T item7 = .Item
		              = .

		            System.Boolean boolean3 = ProjectM.GameplayEventIdMapping.Check()

		            if (boolean3 != False)
		                Unity.Entities.Entity spellSource3 = gameplayEvent.SpellSource

		                T item8 = .Item
		                  = .

		                System.Boolean boolean4 = .CheckConditionGroup()

		                if (boolean4 != False)

		                    Unity.Entities.DynamicBuffer`1<T> item9 = .Item

		                    T item10 = .Item
		                      = .

		                    ProjectM.GameplayEventIdMapping.MarkUsed()

		                    T item11 = .Item

		                    Unity.Entities.Entity item12 = .Item

		                    Unity.Entities.Entity entity = .Instantiate(item12) //(Entity e)

		                    System.Boolean boolean5 = .HasComponent(item12) //(Entity entity)

		                    if (boolean5 != False)

		                        ..ctor()
		                    endif
                            

		                    System.Boolean boolean6 = .HasComponent(item12) //(Entity entity)

		                    if (boolean6 == False)
                                goto INSN_180AA31FE
                            endif

		                    INSN_180AA31FE:

		                    System.Boolean boolean7 = .HasComponent(item12) //(Entity entity)

		                    if (boolean7 == False)
                                goto INSN_180AA3292
                            endif
		                      = spellSource3.

		                    [instruction error - managed method being called is null]
		                      = boolean7.

		                    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                    [instruction error - managed method being called is null]

		                    INSN_180AA3292:

		                    System.Boolean boolean8 = .HasComponent(item12) //(Entity entity)

		                    if (boolean8 == False)
                                goto INSN_180AA32E4
                            endif

		                    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                    [instruction error - managed method being called is null]

		                    INSN_180AA32E4:

		                    System.Boolean boolean9 = .HasComponent(item12) //(Entity entity)

		                    if (boolean9 == False)
                                goto INSN_180AA3336
                            endif

		                    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                    [instruction error - managed method being called is null]

		                    INSN_180AA3336:

		                    System.Boolean boolean10 = .HasComponent(item12) //(Entity entity)

		                    if (boolean10 == False)
                                goto INSN_180AA3381
                            endif

		                    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                    [instruction error - managed method being called is null]

		                    INSN_180AA3381:

		                    System.Boolean boolean11 = .HasComponent(item12) //(Entity entity)

		                    if (boolean11 == False)
                                goto INSN_180AA34F9
                            endif

		                    T item13 = .Item
		                      = .

		                    if (item13 == 0)
                                goto INSN_180AA34F9
                            endif

		                    System.Boolean boolean12 = .HasComponent()

		                    if (boolean12 == False)
                                goto INSN_180AA34F9
                            endif

		                    ProjectM.Health item14 = .Item

		                    T item15 = .Item
		                      = .

		                    [instruction error - managed method being called is null]

		                    [instruction error - managed method being called is null]

		                    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                    [instruction error - managed method being called is null]

		                    INSN_180AA34F9:

		                    System.Boolean boolean13 = .HasComponent(entity) //(Entity entity)

		                    if (boolean13 == False)
                                goto INSN_180AA362A
                            endif

		                    Unity.Entities.DynamicBuffer`1<T> item16 = .Item

		                    Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer> dynamicBuffer = .SetBuffer<ProjectM.AggroBuffer>()

		                    ProjectM.AggroUtility.CopyAggro()

		                    Unity.Entities.DynamicBuffer`1<T> item17 = .Item

		                    Unity.Entities.DynamicBuffer`1<ProjectM.AggroDamageHistoryBufferElement> dynamicBuffer2 = .SetBuffer<ProjectM.AggroDamageHistoryBufferElement>()
		                    ulong local67 = 0

		                    System.Int32 length2 = .Length

		                    if (length2 <= 0)
                                goto INSN_180AA362A
                            endif

		                    T item18 = .Item
		                      = .

		                    System.Int32 int32 = .Add()
		                    local67 += 1

		                    System.Int32 length3 = .Length

		                    INSN_180AA362A:

		                    T item19 = .Item
		                      = .

		                    if (constant171 == 0)
                                goto INSN_180AA36A7
                            endif

		                    System.Boolean boolean14 = .HasComponent(item12) //(Entity entity)

		                    if (boolean14 == False)
                                goto INSN_180AA36A7
                            endif

		                    ProjectM.SpawnBuffIfPlayerInRange item20 = .Item
		                    ulong local75 = 0

		                    [instruction error - managed method being called is null]
		                    ulong local76 = 0

		                    [instruction error - managed method being called is null]
		                    ProjectM.PrefabGUID local77 = item20.BuffGUID

		                    INSN_180AA36A7:

		                    System.Boolean boolean15 = .HasComponent(item12) //(Entity entity)

		                    if (boolean15 == False)
                                goto INSN_180AA37AC
                            endif

		                    System.Boolean boolean16 = .HasComponent(item12) //(Entity entity)

		                    if (boolean16 != False)
                                goto INSN_180AA3743
                            endif

		                    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                    INSN_180AA3743:

		                    T item21 = .Item
		                      = .

		                    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                    [instruction error - managed method being called is null]

		                    INSN_180AA37AC:

		                    Unity.Entities.Entity entity2 = .CreateEntity()

		                    .AssertEntitySpawnedWithinECB(entity2) //(Entity entity)

		                    [instruction error - managed method being called is null]
		                else
		                endif
                        
		            endif
                    
		            local15 += 1

		            System.Int32 length4 = .Length

		            if (local13 == 0)
                        goto INSN_180AA389D
                    endif
		            Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer

		            ProjectM.Shared.DestroyUtility.DestroyWithReason()
		        endif
                
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TransformBuffTargetOnGameplayEvent
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		Unity.Entities.BufferFromEntity`1<ProjectM.TransformBuffTargetOnGameplayEvent> getTransformBuffTargetEvents = displayClass.getTransformBuffTargetEvents
		System.Double serverTime = displayClass.serverTime
		  = displayClass.
		this.serverTime = serverTime
		this.getTransformBuffTargetEvents = getTransformBuffTargetEvents
		this. = 
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayEventIdMapping> getEventIdMappings = displayClass.getEventIdMappings
		this.getEventIdMappings = getEventIdMappings
		this. = 
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TransformBuffTargetOnGameplayEvent
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		System.Double serverTime = this.serverTime
		  = this.
		displayClass.serverTime = serverTime
		displayClass.getTransformBuffTargetEvents = constant1
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayEventIdMapping> getEventIdMappings = this.getEventIdMappings
		displayClass.getEventIdMappings = getEventIdMappings
		displayClass. = 
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.prefabLookupMap = prefabLookupMap
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TransformBuffTargetOnGameplayEvent
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TransformBuffTargetOnGameplayEvent/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TransformBuffTargetOnGameplayEvent
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TransformBuffTargetOnGameplayEvent/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.GameplayEvent gameplayEvent = runtimes.For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody(gameplayEvent, entityOwner) //(GameplayEvent& gameplayEvent, EntityOwner& entityOwner)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TransformBuffTargetOnGameplayEvent
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem componentSystem, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(HandleGameplayEventsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass21_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Buff> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Buff>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Buff_0 = constant24
		this._ComponentDataFromEntity_Buff_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Translation_1 = constant28
		this._ComponentDataFromEntity_Translation_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity3 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_Rotation_2 = constant32
		this._ComponentDataFromEntity_Rotation_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Attach> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.Attach>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_Attach_3 = constant36
		this._ComponentDataFromEntity_Attach_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.EntityOwner>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_EntityOwner_4 = constant40
		this._ComponentDataFromEntity_EntityOwner_4.m_Cache = m_Cache5

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityCreator> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.EntityCreator>()
		Unity.Entities.LookupCache m_Cache6 = componentDataFromEntity6.m_Cache
		this._ComponentDataFromEntity_EntityCreator_5 = constant44
		this._ComponentDataFromEntity_EntityCreator_5.m_Cache = m_Cache6

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.LastTranslation> componentDataFromEntity7 = .GetComponentDataFromEntity<ProjectM.LastTranslation>()
		Unity.Entities.LookupCache m_Cache7 = componentDataFromEntity7.m_Cache
		this._ComponentDataFromEntity_LastTranslation_6 = constant48
		this._ComponentDataFromEntity_LastTranslation_6.m_Cache = m_Cache7

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Health> componentDataFromEntity8 = .GetComponentDataFromEntity<ProjectM.Health>()
		Unity.Entities.LookupCache m_Cache8 = componentDataFromEntity8.m_Cache
		this._ComponentDataFromEntity_Health_7 = constant52
		this._ComponentDataFromEntity_Health_7.m_Cache = m_Cache8

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AggroConsumer> componentDataFromEntity9 = .GetComponentDataFromEntity<ProjectM.AggroConsumer>()
		Unity.Entities.LookupCache m_Cache9 = componentDataFromEntity9.m_Cache
		this._ComponentDataFromEntity_AggroConsumer_8 = constant53
		this._ComponentDataFromEntity_AggroConsumer_8.m_Cache = m_Cache9

		Unity.Entities.BufferFromEntity`1<ProjectM.AggroBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.AggroBuffer>()
		  = bufferFromEntity.
		this._BufferFromEntity_AggroBuffer_9 = constant58
		this. = m_Cache9

		Unity.Entities.BufferFromEntity`1<ProjectM.AggroDamageHistoryBufferElement> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.AggroDamageHistoryBufferElement>()
		  = bufferFromEntity2.
		this._BufferFromEntity_AggroDamageHistoryBufferElement_10 = constant62
		this. = m_Cache9

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpawnBuffIfPlayerInRange> componentDataFromEntity10 = .GetComponentDataFromEntity<ProjectM.SpawnBuffIfPlayerInRange>()
		Unity.Entities.LookupCache m_Cache10 = componentDataFromEntity10.m_Cache
		this._ComponentDataFromEntity_SpawnBuffIfPlayerInRange_11 = constant66
		this._ComponentDataFromEntity_SpawnBuffIfPlayerInRange_11.m_Cache = m_Cache10

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpawnTransform> componentDataFromEntity11 = .GetComponentDataFromEntity<ProjectM.SpawnTransform>()
		Unity.Entities.LookupCache m_Cache11 = componentDataFromEntity11.m_Cache
		this._ComponentDataFromEntity_SpawnTransform_12 = constant68
		this._ComponentDataFromEntity_SpawnTransform_12.m_Cache = m_Cache11
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TransformBuffTargetOnGameplayEvent
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TransformBuffTargetOnGameplayEvent <>c__DisplayClass_TransformBuffTargetOnGameplayEvent = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TransformBuffTargetOnGameplayEvent>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TransformBuffTargetOnGameplayEvent>()
		return


