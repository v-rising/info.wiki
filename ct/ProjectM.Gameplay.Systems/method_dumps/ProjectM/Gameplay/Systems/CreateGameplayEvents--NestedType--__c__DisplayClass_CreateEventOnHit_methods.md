Type: <>c__DisplayClass_CreateEventOnHit


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnHit
	System.Void OriginalLambdaBody(ProjectM.Gameplay.Systems.HitTriggerEvent& evt)

		System.Boolean boolean = .HasComponent()

		if (boolean == False)

		    System.Boolean boolean2 = this.HasComponent()

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<T> item = this.Item

		        Unity.Entities.DynamicBuffer`1<T> item2 = this.Item

		        Unity.Entities.DynamicBuffer`1<T> item3 = this.Item
		        ulong local10 = 0

		        System.Boolean boolean3 = .HasComponent()

		        if (boolean3 != False)

		            ProjectM.EntityOwner item4 = .Item
		        endif
                

		        System.Int32 length = .Length

		        if (length <= 0)
                    goto INSN_181DB0AC4
                endif

		        T item5 = .Item
		          = .
		          = .
		          = .

		        T item6 = .Item
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		         += item6

		        if (local10 >= constant45)
                    goto INSN_181DB0AC4
                endif
		          = .
		          = .
		          = .
		          = .
		          = .
		        System.Boolean local16 = local10 <= item6
		        local16 += 1
		        local10 += 1

		        System.Int32 length2 = .Length

		        if (length2 <= 0)
                    goto INSN_181DB0A58
                endif

		        T item7 = .Item

		        if (local16 == item7)
                    goto INSN_181DB0A35
                endif

		        System.Boolean boolean4 = .HasComponent()

		        if (boolean4 == False)
                    goto INSN_181DB0E5C
                endif

		        System.Boolean boolean5 = .HasComponent()

		        if (boolean5 == False)
                    goto INSN_181DB0E5C
                endif

		        System.Boolean boolean6 = .CheckConditionGroup()

		        if (boolean6 != False)
                    goto INSN_181DB0E5C
                endif

		        INSN_181DB0A35:
		        local10 += 1

		        System.Int32 length3 = .Length

		        INSN_181DB0A58:

		        .set_Item()
		        ulong local24 = 0
		        local10 += 1

		        System.Int32 length4 = .Length

		        INSN_181DB0AC4:

		        System.Int32 length5 = .Length

		        if (length5 <= 0)
                    goto INSN_181DB0E0F
                endif

		        T item8 = .Item
		          = .
		          = .

		        System.Int32 length6 = .Length

		        if (length6 <= 0)
                    goto INSN_181DB0DE5
                endif

		        T item9 = .Item

		        System.Boolean boolean7 = .HasComponent()

		        if (boolean7 == False)
                    goto INSN_181DB0C2D
                endif

		        System.Boolean boolean8 = .HasComponent()

		        if (boolean8 == False)
                    goto INSN_181DB0C2D
                endif

		        T item10 = .Item

		        System.Boolean boolean9 = .CheckConditionGroup()

		        if (boolean9 == False)
                    goto INSN_181DB0DC2
                endif

		        INSN_181DB0C2D:

		        T item11 = .Item
		        ulong local36 = 0

		        [instruction error - managed method being called is null]

		        ProjectM.GameplayEvent.Create()

		        System.Boolean boolean10 = .HasComponent()

		        if (boolean10 == False)
                    goto INSN_181DB0DC2
                endif

		        System.Boolean boolean11 = .HasComponent()

		        if (boolean11 == False)
                    goto INSN_181DB0DC2
                endif

		        ProjectM.ControlledBy item12 = .Item
		        ulong local41 = 0

		        [instruction error - managed method being called is null]
		        Unity.Entities.Entity local42 = item12.Controller

		        System.Boolean boolean12 = .HasComponent()

		        if (boolean12 == False)
                    goto INSN_181DB0D61
                endif

		        ProjectM.PrefabGUID item13 = .Item
		        System.Int32 local45 = item13.GuidHash

		        INSN_181DB0D61:

		        Unity.Entities.Entity entity = .CreateEntity()

		        .AddComponent<ProjectM.ProgressAchievementEventV2>()

		        INSN_181DB0DC2:
		        local24 += 1

		        System.Int32 length7 = .Length

		        INSN_181DB0DE5:
		        local45 += 1

		        System.Int32 length8 = .Length

		        INSN_181DB0E0F:
		    endif
            
		    return

		    INSN_181DB0E5C:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnHit
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.CreateGameplayEvents/<>c__DisplayClass11_0& displayClass)
		Unity.Entities.BufferFromEntity`1<ProjectM.CreateGameplayEventsOnHit> getCreateGameplayEventsOnHit = displayClass.getCreateGameplayEventsOnHit
		  = displayClass.
		this.getCreateGameplayEventsOnHit = getCreateGameplayEventsOnHit
		this. = 
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayCondition> getGameplayConditions = displayClass.getGameplayConditions
		this.getGameplayConditions = getGameplayConditions
		this. = 
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayConditionGroup> getGameplayConditionsGroups = displayClass.getGameplayConditionsGroups
		this.getGameplayConditionsGroups = getGameplayConditionsGroups
		this. = 
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnHit
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.CreateGameplayEvents/<>c__DisplayClass11_0& displayClass)
		  = this.
		displayClass.getCreateGameplayEventsOnHit = constant1
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayCondition> getGameplayConditions = this.getGameplayConditions
		displayClass.getGameplayConditions = getGameplayConditions
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayConditionGroup> getGameplayConditionsGroups = this.getGameplayConditionsGroups
		displayClass.getGameplayConditionsGroups = getGameplayConditionsGroups
		displayClass. = 
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnHit
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnHit/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnHit
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnHit/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Gameplay.Systems.HitTriggerEvent hitTriggerEvent = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnHit
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.CreateGameplayEvents componentSystem, ProjectM.Gameplay.Systems.CreateGameplayEvents/<>c__DisplayClass11_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CreateGameplayEvents componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass11_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Gameplay.Systems.CreateGameplayEvents/Countered> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Gameplay.Systems.CreateGameplayEvents/Countered>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Countered_0 = constant17
		this._ComponentDataFromEntity_Countered_0.m_Cache = m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.HitTrigger> bufferFromEntity = .GetBufferFromEntity<ProjectM.HitTrigger>()
		  = bufferFromEntity.
		this._BufferFromEntity_HitTrigger_1 = constant20
		this. = m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.HitColliderCast> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.HitColliderCast>()
		  = bufferFromEntity2.
		this._BufferFromEntity_HitColliderCast_2 = constant24
		this. = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.EntityOwner>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_EntityOwner_3 = constant28
		this._ComponentDataFromEntity_EntityOwner_3.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.GiveAchievementOnHit> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.GiveAchievementOnHit>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_GiveAchievementOnHit_4 = constant32
		this._ComponentDataFromEntity_GiveAchievementOnHit_4.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ControlledBy> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.ControlledBy>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_ControlledBy_5 = constant36
		this._ComponentDataFromEntity_ControlledBy_5.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_6 = constant38
		this._ComponentDataFromEntity_PrefabGUID_6.m_Cache = m_Cache5
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnHit
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnHit/ProjectM.Gameplay.Systems.RunWithoutJobSystem_00001256$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnHit
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnHit <>c__DisplayClass_CreateEventOnHit = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnHit>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnHit>()
		return


