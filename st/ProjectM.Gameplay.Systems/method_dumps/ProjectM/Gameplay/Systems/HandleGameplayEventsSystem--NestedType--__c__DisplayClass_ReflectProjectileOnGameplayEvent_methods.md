Type: <>c__DisplayClass_ReflectProjectileOnGameplayEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ReflectProjectileOnGameplayEvent
	System.Void OriginalLambdaBody(ProjectM.GameplayEvent& gameplayEvent, ProjectM.EntityOwner& entityOwner)
		ulong local3 = 0
		Unity.Entities.Entity spellSource = gameplayEvent.SpellSource

		System.Boolean boolean = this.HasComponent(spellSource) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<T> item = this.Item
		    ulong local8 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		        T item3 = .Item

		        T item4 = .Item

		        System.Boolean boolean2 = ProjectM.GameplayEventIdMapping.Check()

		        if (boolean2 != False)
		            Unity.Entities.Entity spellTarget = gameplayEvent.SpellTarget

		            System.Boolean boolean3 = .HasComponent(spellTarget) //(Entity entity)

		            if (boolean3 != False)

		                T item5 = .Item

		                if ( != 0)

		                    T item6 = .Item

		                    if ( != 1)
                                goto INSN_180A9E20C
                            endif

		                    T item7 = .Item
		                else

		                    T item8 = .Item

		                    [instruction error - managed method being called is null]
		                      = .

		                    Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.LookRotation()
		                endif
                        

		                .set_Item()

		                INSN_180A9E20C:

		                T item9 = .Item

		                .set_Item()
		                Unity.Entities.Entity spellSource2 = gameplayEvent.SpellSource
		                Unity.Entities.Entity spellTarget2 = gameplayEvent.SpellTarget

		                T item10 = .Item
		                  = .

		                .set_Item(spellTarget2, spellSource2) //(Entity entity, T value)

		                .set_Item()
		            endif
                    
		            local8 += 1

		            System.Int32 length2 = .Length
		        endif
                
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ReflectProjectileOnGameplayEvent
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		Unity.Entities.BufferFromEntity`1<ProjectM.ReflectProjectileOnGameplayEvent> getReflectEvents = displayClass.getReflectEvents
		System.Double serverTime = displayClass.serverTime
		  = displayClass.
		this.serverTime = serverTime
		this.getReflectEvents = getReflectEvents
		this. = 
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayEventIdMapping> getEventIdMappings = displayClass.getEventIdMappings
		this.getEventIdMappings = getEventIdMappings
		this. = 
		Unity.Entities.LookupCache m_Cache = displayClass.getSetRotation.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> getSetRotation = displayClass.getSetRotation
		this.getSetRotation = getSetRotation
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> getSetTeam = displayClass.getSetTeam
		this.getSetRotation.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = displayClass.getSetTeam.m_Cache
		this.getSetTeam = getSetTeam
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> getSetEntityOwner = displayClass.getSetEntityOwner
		this.getSetTeam.m_Cache = m_Cache2
		Unity.Entities.LookupCache m_Cache3 = displayClass.getSetEntityOwner.m_Cache
		this.getSetEntityOwner = getSetEntityOwner
		this.getSetEntityOwner.m_Cache = m_Cache3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ReflectProjectileOnGameplayEvent
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		System.Double serverTime = this.serverTime
		  = this.
		displayClass.serverTime = serverTime
		displayClass.getReflectEvents = constant1
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayEventIdMapping> getEventIdMappings = this.getEventIdMappings
		displayClass.getEventIdMappings = getEventIdMappings
		displayClass. = 
		Unity.Entities.LookupCache m_Cache = this.getSetRotation.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> getSetRotation = this.getSetRotation
		displayClass.getSetRotation = getSetRotation
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> getSetTeam = this.getSetTeam
		displayClass.getSetRotation.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = this.getSetTeam.m_Cache
		displayClass.getSetTeam = getSetTeam
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> getSetEntityOwner = this.getSetEntityOwner
		displayClass.getSetTeam.m_Cache = m_Cache2
		Unity.Entities.LookupCache m_Cache3 = this.getSetEntityOwner.m_Cache
		displayClass.getSetEntityOwner = getSetEntityOwner
		displayClass.getSetEntityOwner.m_Cache = m_Cache3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ReflectProjectileOnGameplayEvent
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ReflectProjectileOnGameplayEvent/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ReflectProjectileOnGameplayEvent
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ReflectProjectileOnGameplayEvent/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.GameplayEvent gameplayEvent = runtimes.For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ReflectProjectileOnGameplayEvent
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem componentSystem, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(HandleGameplayEventsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass21_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Projectile> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Projectile>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Projectile_0 = constant13
		this._ComponentDataFromEntity_Projectile_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Rotation_1 = constant15
		this._ComponentDataFromEntity_Rotation_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ReflectProjectileOnGameplayEvent
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ReflectProjectileOnGameplayEvent/ProjectM.Gameplay.Systems.RunWithoutJobSystem_00001313$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ReflectProjectileOnGameplayEvent
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ReflectProjectileOnGameplayEvent <>c__DisplayClass_ReflectProjectileOnGameplayEvent = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ReflectProjectileOnGameplayEvent>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ReflectProjectileOnGameplayEvent>()
		return


