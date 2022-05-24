Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEventOnAbilityImpairedSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.CreateGameplayEventsOnAbilityImpaired>& events)

		if (constant2 == 0)
		endif
        
		ulong local3 = 0

		[instruction error - managed method being called is null]

		System.Boolean boolean = this.HasComponent(entity) //(Entity entity)

		if (boolean == False)
            goto INSN_1807547AA
        endif

		ProjectM.EntityOwner item = this.Item

		INSN_1807547AA:
		ulong local6 = 0

		System.Int32 length = events.Length

		if (length <= 0)
            goto INSN_180754CEC
        endif

		T item2 = .Item
		ulong local9 = 0
		  = .

		[instruction error - managed method being called is null]

		if ( != 5)
            goto INSN_180754865
        endif

		System.Boolean boolean2 = this.HasComponent()

		if (boolean2 != False)
            goto INSN_180754850
        endif

		INSN_180754850:

		ProjectM.EntityOwner item3 = this.Item

		INSN_180754865:

		if ( != 1)
            goto INSN_1807548A5
        endif

		System.Boolean boolean3 = .HasComponent(entity) //(Entity entity)

		if (boolean3 == False)
            goto INSN_1807548A5
        endif

		T item4 = .Item

		INSN_1807548A5:

		T item5 = .Item

		if ( != 2)
            goto INSN_180754919
        endif

		System.Boolean boolean4 = .HasComponent(entity) //(Entity entity)

		if (boolean4 == False)
            goto INSN_180754919
        endif

		T item6 = .Item

		INSN_180754919:

		System.Boolean boolean5 = .HasComponent(entity) //(Entity entity)

		if (boolean5 == False)
            goto INSN_180754CA8
        endif
		  = boolean5.
		this.getAbilityBar = constant57
		  = boolean5.
		this.getAbilityBar = 
		  = boolean5.
		this.getAbilityBar = constant57
		  = boolean5.
		this.getAbilityBar = 
		  = boolean5.
		this.getAbilityBar = constant57
		  = boolean5.
		this.getAbilityBar = 
		  = boolean5.
		this.getAbilityBar = constant57
		  = boolean5.
		this.getAbilityBar = 
		  = boolean5.
		  = boolean5.
		this.getAbilityBar = constant57
		this.getAbilityBar = 
		this.getAbilityBar = boolean5
		  = boolean5.
		  = boolean5.
		this.getAbilityBar = constant58
		  = boolean5.
		this.getAbilityBar = 
		  = boolean5.
		this.getAbilityBar = constant58
		  = boolean5.
		this.getAbilityBar = 
		  = boolean5.
		this.getAbilityBar = constant58
		  = boolean5.
		this.getAbilityBar = 
		  = boolean5.
		this.getAbilityBar = constant58
		  = boolean5.
		this.getAbilityBar = 
		  = boolean5.
		this.getAbilityBar = constant58
		this.getAbilityBar = 
		this.getAbilityBar = boolean5

		System.Boolean boolean6 = ProjectM.ModifiableBool.op_Implicit()

		if (boolean6 != False)
            goto INSN_180754C6E
        endif
		ulong local20 = 0

		[instruction error - managed method being called is null]

		if (boolean6 != True)
            goto INSN_180754A9E
        endif

		System.Boolean boolean7 = .HasComponent(entity) //(Entity entity)

		if (boolean7 == False)
            goto INSN_180754ACD
        endif

		T item7 = .Item

		INSN_180754A9E:

		if (item7 != 0)
            goto INSN_180754ACD
        endif

		System.Boolean boolean8 = this.HasComponent(entity) //(Entity entity)

		if (boolean8 == False)
            goto INSN_180754ACD
        endif

		ProjectM.EntityOwner item8 = this.Item

		INSN_180754ACD:

		T item9 = .Item

		System.Boolean boolean9 = .HasComponent(entity) //(Entity entity)

		if (boolean9 == False)
            goto INSN_180754B3D
        endif

		T item10 = .Item

		INSN_180754B3D:
		Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity

		System.Boolean boolean10 = .HasComponent(entity) //(Entity entity)

		if (boolean10 == False)
            goto INSN_180754BA5
        endif

		T item11 = .Item

		INSN_180754BA5:
		  = .

		System.Boolean boolean11 = .HasComponent(entity) //(Entity entity)

		if (boolean11 == False)
            goto INSN_180754BF7
        endif

		T item12 = .Item
		  = .

		INSN_180754BF7:
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		ulong local34 = 0

		[instruction error - managed method being called is null]

		ProjectM.GameplayEvent.Create()

		INSN_180754C6E:

		System.Boolean boolean12 = ProjectM.ModifiableBool.op_Implicit()
		System.Boolean local39 = boolean12 == False

		events.set_Item(local6, entity) //(Int32 index, T value)

		INSN_180754CA8:
		local6 += 1

		System.Int32 length2 = events.Length

		INSN_180754CEC:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEventOnAbilityImpairedSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.CreateGameplayEventOnAbilityImpairedSystem/<>c__DisplayClass0_0& displayClass)
		  = displayClass.
		this.getEntityOwner = constant1
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Buff> getBuff = displayClass.getBuff
		this. = 
		Unity.Entities.LookupCache m_Cache = displayClass.getBuff.m_Cache
		this.getBuff = getBuff
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityBar_Shared> getAbilityBar = displayClass.getAbilityBar
		this.getBuff.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = displayClass.getAbilityBar.m_Cache
		this.getAbilityBar = getAbilityBar
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> getRotation = displayClass.getRotation
		this.getAbilityBar.m_Cache = m_Cache2
		Unity.Entities.LookupCache m_Cache3 = displayClass.getRotation.m_Cache
		this.getRotation = getRotation
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> getTranslation = displayClass.getTranslation
		this.getRotation.m_Cache = m_Cache3
		Unity.Entities.LookupCache m_Cache4 = displayClass.getTranslation.m_Cache
		this.getTranslation = getTranslation
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.getTranslation.m_Cache = m_Cache4
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEventOnAbilityImpairedSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.CreateGameplayEventOnAbilityImpairedSystem/<>c__DisplayClass0_0& displayClass)
		  = this.
		displayClass.getEntityOwner = constant1
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Buff> getBuff = this.getBuff
		displayClass. = 
		Unity.Entities.LookupCache m_Cache = this.getBuff.m_Cache
		displayClass.getBuff = getBuff
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityBar_Shared> getAbilityBar = this.getAbilityBar
		displayClass.getBuff.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = this.getAbilityBar.m_Cache
		displayClass.getAbilityBar = getAbilityBar
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> getRotation = this.getRotation
		displayClass.getAbilityBar.m_Cache = m_Cache2
		Unity.Entities.LookupCache m_Cache3 = this.getRotation.m_Cache
		displayClass.getRotation = getRotation
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> getTranslation = this.getTranslation
		displayClass.getRotation.m_Cache = m_Cache3
		Unity.Entities.LookupCache m_Cache4 = this.getTranslation.m_Cache
		displayClass.getTranslation = getTranslation
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.getTranslation.m_Cache = m_Cache4
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEventOnAbilityImpairedSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.CreateGameplayEventOnAbilityImpairedSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEventOnAbilityImpairedSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.CreateGameplayEventOnAbilityImpairedSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEventOnAbilityImpairedSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.CreateGameplayEventOnAbilityImpairedSystem componentSystem, ProjectM.Gameplay.Systems.CreateGameplayEventOnAbilityImpairedSystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CreateGameplayEventOnAbilityImpairedSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpellTarget> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.SpellTarget>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_SpellTarget_0 = constant10
		this._ComponentDataFromEntity_SpellTarget_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEventOnAbilityImpairedSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.CreateGameplayEventOnAbilityImpairedSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Gameplay.Systems.RunWithoutJobSystem_000011D1$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEventOnAbilityImpairedSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.CreateGameplayEventOnAbilityImpairedSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.CreateGameplayEventOnAbilityImpairedSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.CreateGameplayEventOnAbilityImpairedSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


