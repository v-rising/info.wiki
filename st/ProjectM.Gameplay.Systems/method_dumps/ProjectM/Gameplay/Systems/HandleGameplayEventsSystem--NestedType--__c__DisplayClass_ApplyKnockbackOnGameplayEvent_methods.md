Type: <>c__DisplayClass_ApplyKnockbackOnGameplayEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ApplyKnockbackOnGameplayEvent
	System.Void OriginalLambdaBody(ProjectM.GameplayEvent& gameplayEvent, ProjectM.EntityOwner& entityOwner)
		ulong local3 = 0
		ulong local6 = 0
		Unity.Entities.Entity spellSource = gameplayEvent.SpellSource

		System.Boolean boolean = this.HasComponent(spellSource) //(Entity entity)

		if (boolean != False)

		    T item = this.Item

		    Unity.Entities.DynamicBuffer`1<T> item2 = this.Item
		    ulong local14 = 0

		    System.Int32 length = this.Length

		    if (length > 0)
		        ulong local16 = 0

		        T item3 = this.Item
		          = .
		        this.conditionChecker.ServerDebugSettings.EveryoneIsAdmin = constant55
		          = .
		        this.conditionChecker.ServerDebugSettings.EveryoneIsAdmin = 
		          = .
		        this.conditionChecker.ServerDebugSettings.EveryoneIsAdmin = constant55
		          = .
		        this.conditionChecker.ServerDebugSettings.EveryoneIsAdmin = 
		          = .
		        this.conditionChecker.ServerDebugSettings.EveryoneIsAdmin = constant55
		          = .
		        this.conditionChecker.ServerDebugSettings.EveryoneIsAdmin = 
		          = .
		        this.conditionChecker.ServerDebugSettings.EveryoneIsAdmin = constant55
		        this.conditionChecker.ServerDebugSettings.EveryoneIsAdmin = 
		          = .
		        this.conditionChecker.ServerDebugSettings.EveryoneIsAdmin = constant56
		          = .
		        this.conditionChecker.ServerDebugSettings.EveryoneIsAdmin = 
		          = .
		        this.conditionChecker.ServerDebugSettings.EveryoneIsAdmin = constant56
		          = .
		        this.conditionChecker.ServerDebugSettings.EveryoneIsAdmin = 
		          = .
		        this.conditionChecker.ServerDebugSettings.EveryoneIsAdmin = constant56
		          = .
		        this.conditionChecker.ServerDebugSettings.EveryoneIsAdmin = 
		        this.conditionChecker.ServerDebugSettings.EveryoneIsAdmin = constant56

		        Unity.Entities.DynamicBuffer`1<T> item4 = .Item

		        System.Boolean boolean2 = ProjectM.GameplayEventIdMapping.Check()

		        if (boolean2 != False)

		            T item5 = .Item
		              = .
		            this.conditionChecker.ServerDebugSettings.EveryoneIsAdmin = constant62
		              = .
		            this.conditionChecker.ServerDebugSettings.EveryoneIsAdmin = 
		              = .
		            this.conditionChecker.ServerDebugSettings.EveryoneIsAdmin = constant62
		              = .
		            this.conditionChecker.ServerDebugSettings.EveryoneIsAdmin = 
		              = .
		            this.conditionChecker.ServerDebugSettings.EveryoneIsAdmin = constant62
		              = .
		            this.conditionChecker.ServerDebugSettings.EveryoneIsAdmin = 
		              = .
		            this.conditionChecker.ServerDebugSettings.EveryoneIsAdmin = constant62
		            this.conditionChecker.ServerDebugSettings.EveryoneIsAdmin = 
		              = .
		            this.conditionChecker.ServerDebugSettings.EveryoneIsAdmin = constant63
		              = .
		            this.conditionChecker.ServerDebugSettings.EveryoneIsAdmin = 
		              = .
		            this.conditionChecker.ServerDebugSettings.EveryoneIsAdmin = constant63
		              = .
		            this.conditionChecker.ServerDebugSettings.EveryoneIsAdmin = 
		              = .
		            this.conditionChecker.ServerDebugSettings.EveryoneIsAdmin = constant63
		              = .
		            this.conditionChecker.ServerDebugSettings.EveryoneIsAdmin = 
		            this.conditionChecker.ServerDebugSettings.EveryoneIsAdmin = constant63

		            System.Boolean boolean3 = .CheckConditionGroup()

		            if (boolean3 != False)
		                Unity.Entities.Entity target = gameplayEvent.Target

		                if (boolean3 != False)

		                    if (boolean3 == True)
		                    else
		                    endif
                            

		                    System.Boolean boolean4 = .HasComponent(target) //(Entity entity)

		                    if (boolean4 == False)
                                goto INSN_18052039B
                            endif

		                    Unity.Entities.DynamicBuffer`1<T> item6 = .Item

		                    ProjectM.GameplayEventIdMapping.MarkUsed()

		                    T item7 = .Item

		                    if (item7 >= 16)
                                goto INSN_180520341
                            endif

		                    [instruction error - managed method being called is null]

		                    if (item7 == 0)
                                goto INSN_18051F9BA
                            endif

		                    System.Boolean boolean5 = .HasComponent()

		                    if (boolean5 != False)
                                goto INSN_18051F6AF
                            endif

		                    System.Boolean boolean6 = .HasComponent()

		                    if (boolean6 == False)
                                goto INSN_18051F771
                            endif

		                    ProjectM.UnitLevel item8 = .Item

		                    INSN_18051F6AF:
		                    ulong local39 = 0
		                    this.getUnitLevel = constant93
		                      = item8.
		                    this.getUnitLevel = 
		                      = item8.
		                    this.getUnitLevel = constant93
		                      = item8.
		                    this.getUnitLevel = 
		                      = item8.
		                    this.getUnitLevel = constant93
		                      = item8.
		                    this.getUnitLevel = 
		                      = item8.
		                    this.getUnitLevel = constant93
		                      = item8.
		                    this.getUnitLevel = 
		                    this.getUnitLevel = constant94
		                      = item8.
		                    this.getUnitLevel = 
		                      = item8.
		                    this.getUnitLevel = constant94
		                      = item8.
		                    this.getUnitLevel = 
		                      = item8.
		                    this.getUnitLevel = constant94
		                      = item8.
		                    this.getUnitLevel = 
		                      = item8.
		                    this.getUnitLevel = item8

		                    System.Single fullLevel = .GetFullLevel()

		                    ..ctor(local39) //(T value)

		                    INSN_18051F771:

		                    if ( == 0)
                                goto INSN_18051F80E
                            endif

		                    System.Single value = .Value
		                    fullLevel = value

		                    ..ctor()

		                    if ( == 0)
                                goto INSN_18051F80E
                            endif

		                    if (local35 == 0)
                                goto INSN_18051F807
                            endif

		                    ..ctor()

		                    INSN_18051F807:
		                    ulong local43 = 0

		                    INSN_18051F80E:

		                    System.Boolean boolean7 = .HasComponent(target) //(Entity entity)

		                    if (boolean7 != False)
                                goto INSN_18051F902
                            endif

		                    System.Boolean boolean8 = .HasComponent(target) //(Entity entity)

		                    if (boolean8 == False)
                                goto INSN_18051F92D
                            endif
		                    ulong local47 = 0
		                    this.getEquipment = constant112
		                      = boolean8.
		                    this.getEquipment = fullLevel
		                      = boolean8.
		                    this.getEquipment = constant112
		                      = boolean8.
		                    this.getEquipment = fullLevel
		                      = boolean8.
		                    this.getEquipment = constant112
		                      = boolean8.
		                    this.getEquipment = fullLevel
		                      = boolean8.
		                    this.getEquipment = constant112
		                      = boolean8.
		                    this.getEquipment = fullLevel
		                    this.getEquipment = constant113
		                      = boolean8.
		                    this.getEquipment = fullLevel
		                      = boolean8.
		                    this.getEquipment = constant113
		                      = boolean8.
		                    this.getEquipment = fullLevel
		                      = boolean8.
		                    this.getEquipment = constant113
		                      = boolean8.
		                    this.getEquipment = fullLevel
		                      = boolean8.
		                    this.getEquipment = boolean8

		                    System.Single fullLevel2 = .GetFullLevel()
		                    fullLevel = fullLevel2

		                    INSN_18051F902:

		                    ProjectM.UnitLevel item9 = .Item

		                    ..ctor(local47) //(T value)

		                    INSN_18051F92D:

		                    if (constant118 == 0)
                                goto INSN_18051F96F
                            endif

		                    System.Single value2 = .Value
		                    fullLevel = value2

		                    ..ctor()

		                    INSN_18051F96F:

		                    if ( == 0)
                                goto INSN_18051F9B2
                            endif

		                    if (constant124 == 0)
                                goto INSN_18051F9B2
                            endif

		                    INSN_18051F9B2:

		                    INSN_18051F9BA:

		                    if (entityOwner != 0)
                                goto INSN_18051F9C9
                            endif

		                    if (constant84 != 2)
                                goto INSN_1805202A1
                            endif

		                    INSN_18051F9C9:

		                    [instruction error - managed method being called is null]

		                    if (local44 != 0)
                                goto INSN_18051F9F6
                            endif

		                    INSN_18051F9F6:

		                    Unity.Entities.Entity item10 = .Item
		                    ulong local58 = 0
		                    System.Int32 2 = 2

		                    System.Boolean boolean9 = ProjectM.BuffUtility.TrySpawnBuff()

		                    if (boolean9 == False)
                                goto INSN_1805202A8
                            endif

		                    if (constant84 != 1)
                                goto INSN_18051FB09
                            endif

		                    INSN_18051FB09:

		                    if (constant84 == 2)
                                goto INSN_180520161
                            endif

		                    if (constant84 == 4)
                                goto INSN_18052012B
                            endif

		                    if (constant84 == 3)
                                goto INSN_18051FB2D
                            endif

		                    if (constant84 != 5)
                                goto INSN_18051FD2C
                            endif

		                    INSN_18051FB2D:
		                    Unity.Entities.Entity spellSource2 = gameplayEvent.SpellSource

		                    System.Boolean boolean10 = .HasComponent(spellSource2) //(Entity entity)

		                    if (boolean10 == False)
                                goto INSN_18051FD2C
                            endif
		                    Unity.Entities.Entity spellSource3 = gameplayEvent.SpellSource

		                    ProjectM.EntityOwner item11 = .Item

		                    System.Boolean boolean11 = .HasComponent()

		                    if (boolean11 == False)
                                goto INSN_18051FD25
                            endif

		                    System.Boolean boolean12 = .HasComponent()

		                    if (boolean12 == False)
                                goto INSN_18051FD25
                            endif

		                    T item12 = .Item
		                      = .

		                    T item13 = .Item

		                    if (constant84 == 3)
                                goto INSN_18051FC18
                            endif
		                      = .

		                    INSN_18051FC18:
		                      = .

		                    Unity.Mathematics.float2 float2 = Unity.Mathematics.math.normalizesafe()

		                    if (constant48 <= local16)
                                goto INSN_18051FD25
                            endif

		                    if (constant48 != local16)
                                goto INSN_18051FCA6
                            endif

		                    if (constant48 != local16)
                                goto INSN_18051FCA0
                            endif

		                    INSN_18051FCA0:
		                    System.Int64 local73 = 1

		                    if (local73 == 0)
                                goto INSN_18051FD25
                            endif

		                    INSN_18051FCA6:

		                    Unity.Mathematics.float3 float3 = Float2Extensions.Float3FromXz()

		                    Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.LookRotation()

		                    INSN_18051FD25:

		                    INSN_18051FD2C:
		                    Unity.Entities.Entity spellSource4 = gameplayEvent.SpellSource

		                    ProjectM.EntityOwner item14 = .Item

		                    System.Boolean boolean13 = .HasComponent()

		                    if (boolean13 != False)

		                        System.Boolean boolean14 = .HasComponent()

		                        if (boolean14 != False)

		                            T item15 = .Item
		                              = .

		                            T item16 = .Item
		                              = .

		                            Unity.Assertions.Assert.IsTrue()

		                            [instruction error - managed method being called is null]
		                        endif
                                
		                        System.Single local88 =  * 0.017453292

		                        Unity.Mathematics.quaternion quaternion2 = Unity.Mathematics.math.mul()

		                        .SetComponent<Unity.Transforms.Rotation>()

		                        T item17 = .Item
		                          = .
		                          = .
		                          = .

		                        .SetComponent<ProjectM.Dash>()

		                        ProjectM.LifeTime item18 = .Item
		                          = local12 * .

		                        .SetComponent<ProjectM.LifeTime>()

		                        T item19 = .Item
		                          = .
		                        System.Boolean local97 = constant170 == 2

		                        .SetComponent<ProjectM.Knockback>()

		                        INSN_18052012B:

		                        if (constant170 == 2)
                                    goto INSN_180520161
                                endif

		                        INSN_180520161:

		                        Unity.Mathematics.float2 float22 = Unity.Mathematics.math.normalizesafe()

		                        if (local16 > local16)
		                        endwhile
                                
		                        goto INSN_18051FEE9
                                

		                        if (local16 != null)
                                    goto INSN_18052020B
                                endif

		                        if (local16 != null)
                                    goto INSN_180520201
                                endif

		                        INSN_180520201:
		                        System.Int64 local105 = 1

		                        if (local105 != 0)

		                            INSN_18052020B:

		                            Unity.Mathematics.float3 float32 = Float2Extensions.Float3FromXz()

		                            Unity.Mathematics.quaternion quaternion3 = Unity.Mathematics.quaternion.LookRotation()

		                            INSN_1805202A1:

		                            INSN_1805202A8:

		                            if (constant170 != 1)
                                        goto INSN_18052039B
                                    endif
		                            ProjectM.PrefabGUID interruptBuffGuid = this.knockbackAssets.InterruptBuffGuid

		                            Unity.Entities.Entity item20 = .Item
		                            ulong local115 = 0
		                            System.Int32 2 = 2

		                            System.Boolean boolean15 = ProjectM.BuffUtility.TrySpawnBuff()

		                            INSN_180520341:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ApplyKnockbackOnGameplayEvent
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		Unity.Entities.BufferFromEntity`1<ProjectM.ApplyKnockbackOnGameplayEvent> getKnockbackEvents = displayClass.getKnockbackEvents
		System.Double serverTime = displayClass.serverTime
		  = displayClass.
		this.serverTime = serverTime
		this.getKnockbackEvents = getKnockbackEvents
		this. = 
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayEventIdMapping> getEventIdMappings = displayClass.getEventIdMappings
		this.getEventIdMappings = getEventIdMappings
		this. = 
		this.getBuffComponentFuncs = getEventIdMappings
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = getEventIdMappings
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = getEventIdMappings
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = getEventIdMappings
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = getEventIdMappings
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = getEventIdMappings
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = getEventIdMappings
		this.getBuffComponentFuncs = 
		Unity.Entities.LookupCache m_Cache = displayClass.getEquipment.m_Cache
		this.getBuffComponentFuncs = getEventIdMappings
		this.getBuffComponentFuncs = constant4
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Equipment> getEquipment = displayClass.getEquipment
		ProjectM.KnockbackAssetsSingleton knockbackAssets = displayClass.knockbackAssets
		this.knockbackAssets = knockbackAssets
		this.getEquipment = getEquipment
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.UnitLevel> getUnitLevel = displayClass.getUnitLevel
		this.getEquipment.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = displayClass.getUnitLevel.m_Cache
		this.getUnitLevel = getUnitLevel
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.getUnitLevel.m_Cache = m_Cache2
		Unity.Entities.LookupCache m_Cache3 = displayClass.getEntityOwner.m_Cache
		this.prefabLookupMap = prefabLookupMap
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		EntityCommandBufferSafe healthCommandBuffer = displayClass.healthCommandBuffer
		this.healthCommandBuffer = healthCommandBuffer
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> getEntityOwner = displayClass.getEntityOwner
		this.getEntityOwner = getEntityOwner
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> getTranslation = displayClass.getTranslation
		this.getEntityOwner.m_Cache = m_Cache3
		Unity.Entities.LookupCache m_Cache4 = displayClass.getTranslation.m_Cache
		this.getTranslation = getTranslation
		this.getTranslation.m_Cache = m_Cache4
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ApplyKnockbackOnGameplayEvent
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		System.Double serverTime = this.serverTime
		  = this.
		displayClass.serverTime = serverTime
		displayClass.getKnockbackEvents = constant1
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayEventIdMapping> getEventIdMappings = this.getEventIdMappings
		displayClass.getEventIdMappings = getEventIdMappings
		displayClass. = 
		displayClass.getBuffComponentFuncs = getEventIdMappings
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = getEventIdMappings
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = getEventIdMappings
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = getEventIdMappings
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = getEventIdMappings
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = getEventIdMappings
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = getEventIdMappings
		displayClass.getBuffComponentFuncs = 
		Unity.Entities.LookupCache m_Cache = this.getEquipment.m_Cache
		displayClass.getBuffComponentFuncs = getEventIdMappings
		displayClass.getBuffComponentFuncs = constant5
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Equipment> getEquipment = this.getEquipment
		ProjectM.KnockbackAssetsSingleton knockbackAssets = this.knockbackAssets
		displayClass.knockbackAssets = knockbackAssets
		displayClass.getEquipment = getEquipment
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.UnitLevel> getUnitLevel = this.getUnitLevel
		displayClass.getEquipment.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = this.getUnitLevel.m_Cache
		displayClass.getUnitLevel = getUnitLevel
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.getUnitLevel.m_Cache = m_Cache2
		Unity.Entities.LookupCache m_Cache3 = this.getEntityOwner.m_Cache
		displayClass.prefabLookupMap = prefabLookupMap
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		EntityCommandBufferSafe healthCommandBuffer = this.healthCommandBuffer
		displayClass.healthCommandBuffer = healthCommandBuffer
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> getEntityOwner = this.getEntityOwner
		displayClass.getEntityOwner = getEntityOwner
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> getTranslation = this.getTranslation
		displayClass.getEntityOwner.m_Cache = m_Cache3
		Unity.Entities.LookupCache m_Cache4 = this.getTranslation.m_Cache
		displayClass.getTranslation = getTranslation
		displayClass.getTranslation.m_Cache = m_Cache4
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ApplyKnockbackOnGameplayEvent
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ApplyKnockbackOnGameplayEvent/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ApplyKnockbackOnGameplayEvent
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ApplyKnockbackOnGameplayEvent/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.GameplayEvent gameplayEvent = runtimes.For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ApplyKnockbackOnGameplayEvent
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem componentSystem, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(HandleGameplayEventsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass21_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Rotation_0 = constant15
		this._ComponentDataFromEntity_Rotation_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dash> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Dash>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Dash_1 = constant19
		this._ComponentDataFromEntity_Dash_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.LifeTime> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.LifeTime>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_LifeTime_2 = constant23
		this._ComponentDataFromEntity_LifeTime_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Knockback> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.Knockback>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_Knockback_3 = constant25
		this._ComponentDataFromEntity_Knockback_3.m_Cache = m_Cache4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ApplyKnockbackOnGameplayEvent
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ApplyKnockbackOnGameplayEvent/ProjectM.Gameplay.Systems.RunWithoutJobSystem_0000139A$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ApplyKnockbackOnGameplayEvent
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ApplyKnockbackOnGameplayEvent <>c__DisplayClass_ApplyKnockbackOnGameplayEvent = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ApplyKnockbackOnGameplayEvent>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ApplyKnockbackOnGameplayEvent>()
		return


