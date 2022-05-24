Type: <>c__DisplayClass_TriggerDirectionalShieldOnGameplayEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_TriggerDirectionalShieldOnGameplayEvent
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.GameplayEvent& gameplayEvent, ProjectM.EntityOwner& entityOwner)
		Unity.Entities.Entity spellSource = gameplayEvent.SpellSource

		System.Boolean boolean = this.HasComponent(spellSource) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    ..ctor()
		    ulong local9 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        T item2 = .Item
		          = .

		        Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		        System.Boolean boolean2 = ProjectM.GameplayEventIdMapping.Check()

		        if (boolean2 != False)
		            Unity.Entities.Entity target = gameplayEvent.Target

		            System.Boolean boolean3 = .HasComponent(target) //(Entity entity)

		            if (boolean3 == False)

		                ..ctor()

		                T item4 = .Item
		                  = .

		                System.Boolean boolean4 = ProjectM.Physics.Raycasting.SphereCast()
		                ulong local30 = 0

		                System.Int32 length2 = .Length

		                if (length2 > 0)

		                    T item5 = .Item
		                      = .

		                    System.Boolean boolean5 = .HasComponent(local30) //(Entity entity)

		                    if (boolean5 != False)

		                        Unity.Entities.DynamicBuffer`1<T> item6 = .Item
		                        ulong local35 = 0

		                        System.Int32 length3 = .Length

		                        if (length3 > 0)

		                            T item7 = .Item
		                              = .

		                            ProjectM.EntityOwner item8 = .Item

		                            [instruction error - managed method being called is null]

		                            if (item8 == 0)

		                                System.Boolean boolean6 = .CheckFilter()

		                                if (boolean6 != False)

		                                    System.Boolean boolean7 = Unity.Collections.NativeArrayExtensions.Contains<Unity.Entities.Entity, Unity.Entities.Entity>()

		                                    if (boolean7 == False)
                                                goto INSN_181DBB4CD
                                            endif

		                                    .DestroyEntity(entity) //(Entity e)
		                                endif
                                        
		                                local35 += 1

		                                System.Int32 length4 = item8.Length

		                                INSN_181DBB4CD:

		                                item8.Add()

		                                ProjectM.Shared.DestroyUtility.Destroy()
		                                Unity.Entities.Entity spellSource2 = gameplayEvent.SpellSource

		                                .AddComponent<ProjectM.Gameplay.Systems.CreateGameplayEvents/Countered>(spellSource2) //(Entity e)

		                                Unity.Entities.Entity entity = .CreateEntity()

		                                .AddComponent<ProjectM.DirectionalShieldTriggerEvent>()

		                                .AddComponent<ProjectM.EntityOwner>()

		                                .DestroyEntity(entity) //(Entity e)
		                            endif
                                    
		                        endif
                                
		                        local30 += 1

		                        System.Int32 length5 = .Length
		                    endif
                            

		                    .Dispose()
		                else

		                    Unity.Entities.DynamicBuffer`1<T> item9 = .Item
		                    ulong local61 = 0

		                    System.Int32 length6 = .Length

		                    if (length6 <= 0)
                                goto INSN_181DBB900
                            endif

		                    T item10 = .Item
		                      = .

		                    System.Boolean boolean8 = .CheckFilter()

		                    if (boolean8 != False)

		                        System.Boolean boolean9 = Unity.Collections.NativeArrayExtensions.Contains<Unity.Entities.Entity, Unity.Entities.Entity>()

		                        if (boolean9 == False)
                                    goto INSN_181DBB6F1
                                endif

		                        .DestroyEntity(entity) //(Entity e)
		                    endif
                            
		                    local61 += 1

		                    System.Int32 length7 = .Length

		                    INSN_181DBB6F1:

		                    .Add()
		                    Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		                    Unity.Entities.Entity spellSource3 = gameplayEvent.SpellSource
		                    ulong local76 = 0

		                    ProjectM.Shared.DestroyUtility.Destroy(commandBuffer, spellSource3, local76) //(EntityCommandBuffer commandBuffer, Entity entity, DestroyDebugReason debugReason)
		                    Unity.Entities.Entity spellSource4 = gameplayEvent.SpellSource

		                    .AddComponent<ProjectM.Gameplay.Systems.CreateGameplayEvents/Countered>(spellSource4) //(Entity e)

		                    Unity.Entities.Entity entity2 = .CreateEntity()

		                    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.DirectionalShieldTriggerEvent>()

		                    Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.EntityOwner>()

		                    Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.DestroyState>()

		                    Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.DestroyData>()
		                    ulong local86 = 0

		                    local86..ctor(componentType, componentType2, componentType3, componentType4) //(ComponentType a, ComponentType b, ComponentType c, ComponentType d)

		                    .AddComponent()

		                    .SetComponent<ProjectM.DirectionalShieldTriggerEvent>()
		                    Unity.Entities.Entity target2 = gameplayEvent.Target

		                    ProjectM.EntityOwner item11 = .Item

		                    .SetComponent<ProjectM.EntityOwner>(entity2, item11) //(Entity e, T component)

		                    .DestroyEntity(entity) //(Entity e)
		                endif
                        

		                INSN_181DBB900:

		                Unity.Entities.DynamicBuffer`1<T> item12 = .Item

		                ProjectM.GameplayEventIdMapping.MarkUsed()
		            endif
                    
		            local9 += 1

		            System.Int32 length8 = .Length
		        endif
                

		        .Dispose()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_TriggerDirectionalShieldOnGameplayEvent
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.CreateGameplayEvents/<>c__DisplayClass11_0& displayClass)
		Unity.Entities.BufferFromEntity`1<ProjectM.TriggerDirectionalShieldOnGameplayEvent> getDirectionalShieldTriggers = displayClass.getDirectionalShieldTriggers
		System.Double serverTime = displayClass.serverTime
		  = displayClass.
		this.serverTime = serverTime
		this.getDirectionalShieldTriggers = getDirectionalShieldTriggers
		this. = 
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayEventIdMapping> getEventIdMappings = displayClass.getEventIdMappings
		this.getEventIdMappings = getEventIdMappings
		this. = 
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.CreateGameplayEventsOnDirectionalShieldTrigger> getCreateGameplayEventsOnDirectionShieldEvent = displayClass.getCreateGameplayEventsOnDirectionShieldEvent
		this.getCreateGameplayEventsOnDirectionShieldEvent = getCreateGameplayEventsOnDirectionShieldEvent
		this. = 
		this.directionalFilterCheck = getCreateGameplayEventsOnDirectionShieldEvent
		this.directionalFilterCheck = 
		this.directionalFilterCheck = getCreateGameplayEventsOnDirectionShieldEvent
		this.directionalFilterCheck = 
		this.directionalFilterCheck = getCreateGameplayEventsOnDirectionShieldEvent
		this.directionalFilterCheck = 
		this.directionalFilterCheck = getCreateGameplayEventsOnDirectionShieldEvent
		this.directionalFilterCheck = 
		this.directionalFilterCheck = getCreateGameplayEventsOnDirectionShieldEvent
		this.directionalFilterCheck = 
		this.directionalFilterCheck = getCreateGameplayEventsOnDirectionShieldEvent
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.directionalFilterCheck = 
		this.commandBuffer = commandBuffer
		this.collisionWorld = commandBuffer
		this.collisionWorld = 
		this.collisionWorld = commandBuffer
		this.collisionWorld = 
		this.collisionWorld = commandBuffer
		this.collisionWorld = 
		this.collisionWorld = commandBuffer
		this.collisionWorld = 
		this.collisionWorld = commandBuffer
		this.collisionWorld = 
		this.collisionWorld = commandBuffer
		this.collisionWorld = 
		this.collisionWorld = commandBuffer
		System.Int32 groupIndex = displayClass.directionalShieldFilter.GroupIndex
		this.collisionWorld = 
		this.collisionWorld = commandBuffer
		this.directionalShieldFilter.GroupIndex = groupIndex
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_TriggerDirectionalShieldOnGameplayEvent
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.CreateGameplayEvents/<>c__DisplayClass11_0& displayClass)
		System.Double serverTime = this.serverTime
		  = this.
		displayClass.serverTime = serverTime
		displayClass.getDirectionalShieldTriggers = constant1
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayEventIdMapping> getEventIdMappings = this.getEventIdMappings
		displayClass.getEventIdMappings = getEventIdMappings
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.CreateGameplayEventsOnDirectionalShieldTrigger> getCreateGameplayEventsOnDirectionShieldEvent = this.getCreateGameplayEventsOnDirectionShieldEvent
		displayClass.getCreateGameplayEventsOnDirectionShieldEvent = getCreateGameplayEventsOnDirectionShieldEvent
		displayClass. = 
		  = this.
		displayClass.directionalFilterCheck = constant3
		displayClass.directionalFilterCheck = 
		displayClass.directionalFilterCheck = constant3
		displayClass.directionalFilterCheck = 
		displayClass.directionalFilterCheck = constant3
		displayClass.directionalFilterCheck = 
		displayClass.directionalFilterCheck = constant3
		displayClass.directionalFilterCheck = 
		displayClass.directionalFilterCheck = constant3
		displayClass.directionalFilterCheck = 
		displayClass.directionalFilterCheck = constant3
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.directionalFilterCheck = 
		displayClass.commandBuffer = commandBuffer
		displayClass.collisionWorld = commandBuffer
		displayClass.collisionWorld = 
		displayClass.collisionWorld = commandBuffer
		displayClass.collisionWorld = 
		displayClass.collisionWorld = commandBuffer
		displayClass.collisionWorld = 
		displayClass.collisionWorld = commandBuffer
		displayClass.collisionWorld = 
		displayClass.collisionWorld = commandBuffer
		displayClass.collisionWorld = 
		displayClass.collisionWorld = commandBuffer
		displayClass.collisionWorld = 
		displayClass.collisionWorld = commandBuffer
		System.Int32 groupIndex = this.directionalShieldFilter.GroupIndex
		displayClass.collisionWorld = 
		displayClass.collisionWorld = commandBuffer
		displayClass.directionalShieldFilter.GroupIndex = groupIndex
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_TriggerDirectionalShieldOnGameplayEvent
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_TriggerDirectionalShieldOnGameplayEvent/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_TriggerDirectionalShieldOnGameplayEvent
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_TriggerDirectionalShieldOnGameplayEvent/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.GameplayEvent gameplayEvent = .For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_TriggerDirectionalShieldOnGameplayEvent
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.CreateGameplayEvents componentSystem, ProjectM.Gameplay.Systems.CreateGameplayEvents/<>c__DisplayClass11_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CreateGameplayEvents componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass11_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.EntityOwner>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_EntityOwner_0 = constant13
		this._ComponentDataFromEntity_EntityOwner_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Translation_1 = constant15
		this._ComponentDataFromEntity_Translation_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_TriggerDirectionalShieldOnGameplayEvent
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_TriggerDirectionalShieldOnGameplayEvent/ProjectM.Gameplay.Systems.RunWithoutJobSystem_0000125F$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_TriggerDirectionalShieldOnGameplayEvent
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_TriggerDirectionalShieldOnGameplayEvent <>c__DisplayClass_TriggerDirectionalShieldOnGameplayEvent = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_TriggerDirectionalShieldOnGameplayEvent>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_TriggerDirectionalShieldOnGameplayEvent>()
		return


