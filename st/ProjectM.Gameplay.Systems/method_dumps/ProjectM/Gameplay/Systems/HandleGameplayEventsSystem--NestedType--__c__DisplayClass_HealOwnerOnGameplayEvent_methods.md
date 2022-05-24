Type: <>c__DisplayClass_HealOwnerOnGameplayEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_HealOwnerOnGameplayEvent
	System.Void OriginalLambdaBody(ProjectM.GameplayEvent& gameplayEvent, ProjectM.EntityOwner& owner)
		ulong local3 = 0
		ulong local6 = 0
		Unity.Entities.Entity spellSource = gameplayEvent.SpellSource

		System.Boolean boolean = this.HasComponent(spellSource) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item
		    ulong local13 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		        T item3 = .Item
		          = .

		        T item4 = .Item
		          = .

		        System.Boolean boolean2 = ProjectM.GameplayEventIdMapping.Check()

		        if (boolean2 != False)

		            T item5 = .Item
		              = .

		            System.Boolean boolean3 = .CheckConditionGroup()

		            if (boolean3 != False)

		                Unity.Entities.DynamicBuffer`1<T> item6 = .Item

		                T item7 = .Item
		                  = .

		                ProjectM.GameplayEventIdMapping.MarkUsed()

		                T item8 = .Item
		                  = .

		                if (constant52 != 0)

		                    if (constant52 != 0)

		                        if (constant52 != 0)

		                            if (constant52 == 1)
		                            else
		                            else
		                                Unity.Entities.Entity spellSource2 = gameplayEvent.SpellSource

		                                System.Boolean boolean4 = .HasComponent(spellSource2) //(Entity entity)

		                                if (boolean4 != False)

		                                    T item9 = .Item
		                                else
		                                endif
                                        

		                                System.Boolean boolean5 = .HasComponent()

		                                if (boolean5 == False)
                                            goto INSN_180A99A46
                                        endif
		                                System.Int32 outOfCombatStringHash = this.outOfCombatStringHash

		                                if ( != outOfCombatStringHash)
                                            goto INSN_180A996B2
                                        endif

		                                System.Boolean boolean6 = .ContainsKey()

		                                if (boolean6 == False)
                                            goto INSN_180A996B2
                                        endif

		                                System.Single item10 = .Item

		                                INSN_180A996B2:

		                                T item11 = .Item
		                                  = .

		                                System.Boolean boolean7 = .HasComponent()

		                                if (boolean7 == False)
                                            goto INSN_180A99785
                                        endif
		                                  = boolean7.
		                                this._ComponentDataFromEntity_UnitStats_1 = constant88
		                                  = boolean7.
		                                this._ComponentDataFromEntity_UnitStats_1 = constant83
		                                  = boolean7.
		                                this._ComponentDataFromEntity_UnitStats_1 = constant88
		                                  = boolean7.
		                                this._ComponentDataFromEntity_UnitStats_1 = constant83
		                                  = boolean7.
		                                this._ComponentDataFromEntity_UnitStats_1 = constant88
		                                  = boolean7.
		                                this._ComponentDataFromEntity_UnitStats_1 = constant83
		                                  = boolean7.
		                                this._ComponentDataFromEntity_UnitStats_1 = constant88
		                                this._ComponentDataFromEntity_UnitStats_1 = constant83

		                                if (boolean7 != False)
                                            goto INSN_180A99730
                                        endif

		                                INSN_180A99785:
		                                  = boolean7.
		                                this._ComponentDataFromEntity_UnitStats_1 = constant89
		                                  = boolean7.
		                                this._ComponentDataFromEntity_UnitStats_1 = constant83
		                                  = boolean7.
		                                this._ComponentDataFromEntity_UnitStats_1 = constant89
		                                  = boolean7.
		                                this._ComponentDataFromEntity_UnitStats_1 = constant83
		                                  = boolean7.
		                                this._ComponentDataFromEntity_UnitStats_1 = constant89
		                                  = boolean7.
		                                this._ComponentDataFromEntity_UnitStats_1 = constant83
		                                  = boolean7.
		                                this._ComponentDataFromEntity_UnitStats_1 = constant89
		                                this._ComponentDataFromEntity_UnitStats_1 = constant83

		                                if (boolean7 != False)
                                            goto INSN_180A997B0
                                        endif
		                                  = boolean7.
		                                this._ComponentDataFromEntity_UnitStats_1 = constant90
		                                  = boolean7.
		                                this._ComponentDataFromEntity_UnitStats_1 = constant83
		                                  = boolean7.
		                                this._ComponentDataFromEntity_UnitStats_1 = constant90
		                                  = boolean7.
		                                this._ComponentDataFromEntity_UnitStats_1 = constant83
		                                  = boolean7.
		                                  = boolean7.
		                                this._ComponentDataFromEntity_UnitStats_1 = constant90
		                                this._ComponentDataFromEntity_UnitStats_1 = constant83
		                                this._ComponentDataFromEntity_UnitStats_1 = boolean7
		                                  = boolean7.
		                                this._ComponentDataFromEntity_UnitStats_1 = constant91
		                                  = boolean7.
		                                this._ComponentDataFromEntity_UnitStats_1 = constant83
		                                  = boolean7.
		                                this._ComponentDataFromEntity_UnitStats_1 = constant91
		                                  = boolean7.
		                                this._ComponentDataFromEntity_UnitStats_1 = constant83
		                                  = boolean7.
		                                this._ComponentDataFromEntity_UnitStats_1 = constant91
		                                  = boolean7.
		                                this._ComponentDataFromEntity_UnitStats_1 = constant83
		                                  = boolean7.
		                                this._ComponentDataFromEntity_UnitStats_1 = constant91
		                                this._ComponentDataFromEntity_UnitStats_1 = constant83

		                                if (boolean7 != False)
                                            goto INSN_180A99850
                                        endif
		                                  = boolean7.
		                                this._ComponentDataFromEntity_UnitStats_1 = constant92
		                                  = boolean7.
		                                this._ComponentDataFromEntity_UnitStats_1 = constant83
		                                  = boolean7.
		                                this._ComponentDataFromEntity_UnitStats_1 = constant92
		                                  = boolean7.
		                                this._ComponentDataFromEntity_UnitStats_1 = constant83
		                                  = boolean7.
		                                  = boolean7.
		                                this._ComponentDataFromEntity_UnitStats_1 = constant92
		                                this._ComponentDataFromEntity_UnitStats_1 = constant83
		                                this._ComponentDataFromEntity_UnitStats_1 = boolean7

		                                T item12 = .Item
		                                  = .

		                                T item13 = .Item
		                                  = .

		                                T item14 = .Item
		                                  = .

		                                T item15 = .Item
		                                  = .

		                                System.Single single = ProjectM.HealUtility.CalculateHealing()
		                                item10 = single

		                                T item16 = .Item
		                                  = .
		                                System.Int64 local68 = 2

		                                T item17 = .Item
		                                  = .

		                                if (item17 == 0)
                                            goto INSN_180A99A11
                                        endif

		                                INSN_180A99A11:
		                                EntityCommandBufferSafe healthCommandBuffer = this.healthCommandBuffer

		                                Unity.Entities.Entity entity = ProjectM.StatChangeEvent.CreateStatChangeEvent()
		                            endif
                                    
		                            local13 += 1

		                            System.Int32 length2 = .Length
		                        endif
                                
		                    endif
                            
		                    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_HealOwnerOnGameplayEvent
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		Unity.Entities.BufferFromEntity`1<ProjectM.HealOnGameplayEvent> getHealOwnerEvents = displayClass.getHealOwnerEvents
		System.Double serverTime = displayClass.serverTime
		  = displayClass.
		this.serverTime = serverTime
		this.getHealOwnerEvents = getHealOwnerEvents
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
		this.getBuffComponentFuncs = getEventIdMappings
		this.getBuffComponentFuncs = constant4
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,System.Single> increasedHealthRegenOwners = displayClass.increasedHealthRegenOwners
		System.Int32 outOfCombatStringHash = displayClass.outOfCombatStringHash
		this.outOfCombatStringHash = outOfCombatStringHash
		this.increasedHealthRegenOwners = increasedHealthRegenOwners
		EntityCommandBufferSafe healthCommandBuffer = displayClass.healthCommandBuffer
		this.healthCommandBuffer = healthCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_HealOwnerOnGameplayEvent
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		System.Double serverTime = this.serverTime
		  = this.
		displayClass.serverTime = serverTime
		displayClass.getHealOwnerEvents = constant1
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
		displayClass.getBuffComponentFuncs = getEventIdMappings
		displayClass.getBuffComponentFuncs = constant5
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,System.Single> increasedHealthRegenOwners = this.increasedHealthRegenOwners
		System.Int32 outOfCombatStringHash = this.outOfCombatStringHash
		displayClass.outOfCombatStringHash = outOfCombatStringHash
		displayClass.increasedHealthRegenOwners = increasedHealthRegenOwners
		EntityCommandBufferSafe healthCommandBuffer = this.healthCommandBuffer
		displayClass.healthCommandBuffer = healthCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_HealOwnerOnGameplayEvent
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_HealOwnerOnGameplayEvent/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_HealOwnerOnGameplayEvent
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_HealOwnerOnGameplayEvent/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.GameplayEvent gameplayEvent = runtimes.For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_HealOwnerOnGameplayEvent
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem componentSystem, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(HandleGameplayEventsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass21_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Health> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Health>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Health_0 = constant13
		this._ComponentDataFromEntity_Health_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.UnitStats> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.UnitStats>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_UnitStats_1 = constant15
		this._ComponentDataFromEntity_UnitStats_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_HealOwnerOnGameplayEvent
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_HealOwnerOnGameplayEvent/ProjectM.Gameplay.Systems.RunWithoutJobSystem_00001349$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_HealOwnerOnGameplayEvent
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_HealOwnerOnGameplayEvent <>c__DisplayClass_HealOwnerOnGameplayEvent = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_HealOwnerOnGameplayEvent>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_HealOwnerOnGameplayEvent>()
		return


