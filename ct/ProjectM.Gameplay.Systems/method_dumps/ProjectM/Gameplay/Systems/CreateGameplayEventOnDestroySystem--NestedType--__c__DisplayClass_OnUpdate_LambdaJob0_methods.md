Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEventOnDestroySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.CreateGameplayEventsOnDestroy>& events, ProjectM.DestroyData& destroyData)
		ulong local4 = 0

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    ProjectM.EntityOwner item = .Item
		endif
        
		ulong local7 = 0

		System.Int32 length = events.Length

		if (length <= 0)
            goto INSN_181CD7D4A
        endif
		ulong local9 = 0

		[instruction error - managed method being called is null]

		T item2 = local9.Item

		if (item2 == 0)
            goto INSN_181CD7A5F
        endif

		T item3 = local9.Item

		if (item3 != constant28)
            goto INSN_181CD7D0E
        endif

		INSN_181CD7A5F:

		T item4 = local9.Item

		if (item4 != 1)
            goto INSN_181CD7ABD
        endif

		System.Boolean boolean2 = this.HasComponent(entity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_181CD7ABD
        endif

		T item5 = this.Item

		INSN_181CD7ABD:

		T item6 = this.Item

		if (item6 != 5)
            goto INSN_181CD7B0F
        endif

		System.Boolean boolean3 = .HasComponent(entity) //(Entity entity)

		if (boolean3 == False)
            goto INSN_181CD7B0F
        endif

		ProjectM.EntityOwner item7 = .Item

		INSN_181CD7B0F:

		T item8 = .Item

		T item9 = .Item

		T item10 = .Item

		if (item10 != 2)
            goto INSN_181CD7BC4
        endif

		System.Boolean boolean4 = .HasComponent(entity) //(Entity entity)

		if (boolean4 == False)
            goto INSN_181CD7BC4
        endif

		T item11 = .Item

		INSN_181CD7BC4:
		Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity

		System.Boolean boolean5 = .HasComponent(entity) //(Entity entity)

		if (boolean5 == False)
            goto INSN_181CD7C2C
        endif

		T item12 = .Item

		INSN_181CD7C2C:
		ulong local26 = 0

		System.Boolean boolean6 = .HasComponent(entity) //(Entity entity)

		if (boolean6 == False)
            goto INSN_181CD7C72
        endif

		T item13 = .Item
		  = .

		INSN_181CD7C72:

		T item14 = .Item
		ulong local31 = 0

		[instruction error - managed method being called is null]

		ProjectM.GameplayEvent.Create()

		INSN_181CD7D0E:
		local7 += 1

		System.Int32 length2 = events.Length

		INSN_181CD7D4A:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEventOnDestroySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.CreateGameplayEventOnDestroySystem/<>c__DisplayClass0_0& displayClass)
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Buff> getBuff = displayClass.getBuff
		Unity.Entities.LookupCache m_Cache = displayClass.getBuff.m_Cache
		this.getBuff = getBuff
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> getRotation = displayClass.getRotation
		this. = m_Cache
		Unity.Entities.LookupCache m_Cache2 = displayClass.getRotation.m_Cache
		this.getRotation = getRotation
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.getRotation.m_Cache = m_Cache2
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEventOnDestroySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.CreateGameplayEventOnDestroySystem/<>c__DisplayClass0_0& displayClass)
		  = this.
		displayClass.getBuff = constant1
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> getRotation = this.getRotation
		displayClass.getBuff.m_Cache = 
		Unity.Entities.LookupCache m_Cache = this.getRotation.m_Cache
		displayClass.getRotation = getRotation
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.getRotation.m_Cache = m_Cache
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEventOnDestroySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.CreateGameplayEventOnDestroySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEventOnDestroySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.CreateGameplayEventOnDestroySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.DestroyData destroyData = .For(local6) //(Int32 i)
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEventOnDestroySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.CreateGameplayEventOnDestroySystem componentSystem, ProjectM.Gameplay.Systems.CreateGameplayEventOnDestroySystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CreateGameplayEventOnDestroySystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.EntityOwner>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_EntityOwner_0 = constant14
		this._ComponentDataFromEntity_EntityOwner_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpellTarget> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.SpellTarget>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_SpellTarget_1 = constant18
		this._ComponentDataFromEntity_SpellTarget_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity3 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_Translation_2 = constant20
		this._ComponentDataFromEntity_Translation_2.m_Cache = m_Cache3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEventOnDestroySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.CreateGameplayEventOnDestroySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Gameplay.Systems.RunWithoutJobSystem_000011E0$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEventOnDestroySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.CreateGameplayEventOnDestroySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.CreateGameplayEventOnDestroySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.CreateGameplayEventOnDestroySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


