Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEventOnTickSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.CreateGameplayEventsOnTick>& events, ProjectM.PrefabGUID& prefabGUID)

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    ProjectM.EntityOwner item = .Item
		endif
        
		ulong local7 = 0

		System.Int32 length = events.Length

		if (length <= 0)
            goto INSN_181DB5A3E
        endif
		ulong local9 = 0

		T item2 = events.Item
		  = .
		  = .
		  = .

		if (item2 <= 0)
            goto INSN_181DB5981
        endif
		ulong local13 = 0

		[instruction error - managed method being called is null]

		T item3 = local13.Item
		  = .
		  = .

		if (item3 != 1)
            goto INSN_181DB564D
        endif

		System.Boolean boolean2 = this.HasComponent(entity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_181DB564D
        endif

		T item4 = .Item

		INSN_181DB564D:

		T item5 = .Item
		  = .
		  = .

		T item6 = .Item
		  = .
		  = .

		if (item6 != 5)
            goto INSN_181DB56E5
        endif

		System.Boolean boolean3 = .HasComponent(entity) //(Entity entity)

		if (boolean3 == False)
            goto INSN_181DB56E5
        endif

		ProjectM.EntityOwner item7 = .Item

		INSN_181DB56E5:

		T item8 = .Item
		  = .
		  = .

		T item9 = .Item
		  = .
		  = .

		if (item9 != 2)
            goto INSN_181DB5791
        endif

		System.Boolean boolean4 = .HasComponent(entity) //(Entity entity)

		if (boolean4 == False)
            goto INSN_181DB5791
        endif

		T item10 = .Item

		INSN_181DB5791:

		System.Boolean boolean5 = .HasComponent(entity) //(Entity entity)

		if (boolean5 == False)
            goto INSN_181DB57E6
        endif

		T item11 = .Item
		  = .

		INSN_181DB57E6:

		System.Boolean boolean6 = .HasComponent(entity) //(Entity entity)

		if (boolean6 == False)
            goto INSN_181DB5837
        endif

		T item12 = .Item

		INSN_181DB5837:
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer

		T item13 = .Item
		ulong local37 = 0

		[instruction error - managed method being called is null]

		ProjectM.GameplayEvent.Create()

		if (constant62 == 0)
            goto INSN_181DB5921
        endif

		.Add()

		INSN_181DB5921:

		if ( <= local9)
            goto INSN_181DB596E
        endif
		Unity.Mathematics.Random random = this.random
		System.UInt32 local41 = random.state
		this.random = local41

		INSN_181DB596E:

		if ( >= constant26)
            goto INSN_181DB5860
        endif

		INSN_181DB5981:

		events.set_Item()
		local7 += 1

		System.Int32 length2 = events.Length

		INSN_181DB5A3E:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEventOnTickSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.CreateGameplayEventOnTickSystem/<>c__DisplayClass3_0& displayClass)
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Buff> getBuff = displayClass.getBuff
		Unity.Mathematics.Random random = displayClass.random
		Unity.Entities.LookupCache m_Cache = displayClass.getBuff.m_Cache
		this.random = random
		System.Single deltaTime = displayClass.deltaTime
		this.getBuff = getBuff
		this.deltaTime = deltaTime
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this. = m_Cache
		this.commandBuffer = commandBuffer
		Unity.Collections.NativeList`1<ProjectM.Gameplay.Systems.CreateGameplayEventOnTickSystem/CallFunction> functionsToCallList = displayClass.functionsToCallList
		this.functionsToCallList = functionsToCallList
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEventOnTickSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.CreateGameplayEventOnTickSystem/<>c__DisplayClass3_0& displayClass)
		Unity.Mathematics.Random random = this.random
		  = this.
		displayClass.random = random
		System.Single deltaTime = this.deltaTime
		displayClass.getBuff = constant1
		displayClass.deltaTime = deltaTime
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.getBuff.m_Cache = 
		displayClass.commandBuffer = commandBuffer
		Unity.Collections.NativeList`1<ProjectM.Gameplay.Systems.CreateGameplayEventOnTickSystem/CallFunction> functionsToCallList = this.functionsToCallList
		displayClass.functionsToCallList = functionsToCallList
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEventOnTickSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.CreateGameplayEventOnTickSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEventOnTickSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.CreateGameplayEventOnTickSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.PrefabGUID prefabGUID = .For(local6) //(Int32 i)
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEventOnTickSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.CreateGameplayEventOnTickSystem componentSystem, ProjectM.Gameplay.Systems.CreateGameplayEventOnTickSystem/<>c__DisplayClass3_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CreateGameplayEventOnTickSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass3_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.EntityOwner>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_EntityOwner_0 = constant15
		this._ComponentDataFromEntity_EntityOwner_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpellTarget> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.SpellTarget>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_SpellTarget_1 = constant19
		this._ComponentDataFromEntity_SpellTarget_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity3 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_Translation_2 = constant23
		this._ComponentDataFromEntity_Translation_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity4 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_Rotation_3 = constant25
		this._ComponentDataFromEntity_Rotation_3.m_Cache = m_Cache4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEventOnTickSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.CreateGameplayEventOnTickSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Gameplay.Systems.RunWithoutJobSystem_0000121E$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEventOnTickSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.CreateGameplayEventOnTickSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.CreateGameplayEventOnTickSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.CreateGameplayEventOnTickSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


