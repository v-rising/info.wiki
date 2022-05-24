Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPrefabOnDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.SpawnPrefabOnDestroy& spawnPrefabOnDestroy)
		ulong local4 = 0

		Unity.Entities.Entity item = this.Item

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    ProjectM.EntityOwner item2 = .Item
		endif
        

		System.Boolean boolean2 = .HasComponent(item) //(Entity entity)

		if (boolean2 != False)
            goto INSN_181C1D26D
        endif

		Unity.Entities.Entity entity = .Instantiate(item) //(Entity e)

		System.Boolean boolean3 = .HasComponent(item) //(Entity entity)

		if (boolean3 == False)
            goto INSN_181C1D2C1
        endif

		..ctor(entity) //(Entity parent)

		.AssertEntitySpawnedWithinECB(local4) //(Entity entity)

		.SetComponent<Unity.Transforms.Translation>()

		INSN_181C1D26D:
		ulong local14 = 0
		System.Int32 2 = 2

		System.Boolean boolean4 = ProjectM.BuffUtility.TrySpawnBuff()

		if (boolean4 == False)
            goto INSN_181C1D4C9
        endif

		INSN_181C1D2C1:

		System.Boolean boolean5 = .HasComponent(item) //(Entity entity)

		if (boolean5 == False)
            goto INSN_181C1D2F2
        endif

		.SetComponent<ProjectM.EntityOwner>()

		INSN_181C1D2F2:

		System.Boolean boolean6 = .HasComponent(item) //(Entity entity)

		if (boolean6 == False)
            goto INSN_181C1D363
        endif

		[instruction error - managed method being called is null]
		  = boolean6.

		.SetComponent<ProjectM.EntityCreator>()

		INSN_181C1D363:

		System.Boolean boolean7 = .HasComponent(item) //(Entity entity)

		if (boolean7 == False)
            goto INSN_181C1D3DD
        endif

		System.Boolean boolean8 = .HasComponent(entity) //(Entity entity)

		if (boolean8 == False)
            goto INSN_181C1D3DD
        endif

		T item3 = .Item
		  = .

		.SetComponent<Unity.Transforms.Translation>()

		INSN_181C1D3DD:

		System.Boolean boolean9 = .HasComponent(item) //(Entity entity)

		if (boolean9 == False)
            goto INSN_181C1D457
        endif

		System.Boolean boolean10 = .HasComponent(entity) //(Entity entity)

		if (boolean10 == False)
            goto INSN_181C1D457
        endif

		T item4 = .Item
		  = .

		.SetComponent<ProjectM.LastTranslation>()

		INSN_181C1D457:

		System.Boolean boolean11 = .HasComponent(item) //(Entity entity)

		if (boolean11 == False)
            goto INSN_181C1D4C9
        endif

		System.Boolean boolean12 = .HasComponent(entity) //(Entity entity)

		if (boolean12 == False)
            goto INSN_181C1D4C9
        endif

		T item5 = .Item
		  = .

		.SetComponent<ProjectM.SpellTarget>()

		INSN_181C1D4C9:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPrefabOnDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.SpawnPrefabOnDestroySystem/<>c__DisplayClass3_0& displayClass)
		Unity.Entities.LookupCache m_Cache = displayClass.getBuff.m_Cache
		this.prefabMap = constant1
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Buff> getBuff = displayClass.getBuff
		this.getBuff = getBuff
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.getBuff.m_Cache = m_Cache
		this.spawnCommandBuffer = spawnCommandBuffer
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		System.Int64 local6 = 2
		this.getBuffComponentFuncs = commandBuffer
		this.getBuffComponentFuncs = m_Cache
		this.getBuffComponentFuncs = commandBuffer
		this.getBuffComponentFuncs = m_Cache
		this.getBuffComponentFuncs = commandBuffer
		this.getBuffComponentFuncs = m_Cache
		this.getBuffComponentFuncs = commandBuffer
		this.getBuffComponentFuncs = m_Cache
		this.getBuffComponentFuncs = commandBuffer
		this.getBuffComponentFuncs = m_Cache
		this.getBuffComponentFuncs = commandBuffer
		this.getBuffComponentFuncs = m_Cache
		this.getBuffComponentFuncs = commandBuffer
		this.getBuffComponentFuncs = m_Cache
		Unity.Entities.LookupCache m_Cache2 = displayClass.getAttach.m_Cache
		this.getBuffComponentFuncs = commandBuffer
		this.getBuffComponentFuncs = local6
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Attach> getAttach = displayClass.getAttach
		this.getAttach = getAttach
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> getEntityOwner = displayClass.getEntityOwner
		this.getAttach.m_Cache = m_Cache2
		Unity.Entities.LookupCache m_Cache3 = displayClass.getEntityOwner.m_Cache
		this.getEntityOwner = getEntityOwner
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityCreator> getEntityCreator = displayClass.getEntityCreator
		this.getEntityOwner.m_Cache = m_Cache3
		Unity.Entities.LookupCache m_Cache4 = displayClass.getEntityCreator.m_Cache
		this.getEntityCreator = getEntityCreator
		this.getEntityCreator.m_Cache = m_Cache4
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPrefabOnDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.SpawnPrefabOnDestroySystem/<>c__DisplayClass3_0& displayClass)
		Unity.Entities.LookupCache m_Cache = this.getBuff.m_Cache
		displayClass.prefabMap = constant1
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Buff> getBuff = this.getBuff
		displayClass.getBuff = getBuff
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		displayClass.getBuff.m_Cache = m_Cache
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		System.Int64 local6 = 2
		displayClass.commandBuffer = commandBuffer
		displayClass.getBuffComponentFuncs = commandBuffer
		displayClass.getBuffComponentFuncs = m_Cache
		displayClass.getBuffComponentFuncs = commandBuffer
		displayClass.getBuffComponentFuncs = m_Cache
		displayClass.getBuffComponentFuncs = commandBuffer
		displayClass.getBuffComponentFuncs = m_Cache
		displayClass.getBuffComponentFuncs = commandBuffer
		displayClass.getBuffComponentFuncs = m_Cache
		displayClass.getBuffComponentFuncs = commandBuffer
		displayClass.getBuffComponentFuncs = m_Cache
		displayClass.getBuffComponentFuncs = commandBuffer
		displayClass.getBuffComponentFuncs = m_Cache
		displayClass.getBuffComponentFuncs = commandBuffer
		displayClass.getBuffComponentFuncs = m_Cache
		Unity.Entities.LookupCache m_Cache2 = this.getAttach.m_Cache
		displayClass.getBuffComponentFuncs = commandBuffer
		displayClass.getBuffComponentFuncs = local6
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Attach> getAttach = this.getAttach
		displayClass.getAttach = getAttach
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> getEntityOwner = this.getEntityOwner
		displayClass.getAttach.m_Cache = m_Cache2
		Unity.Entities.LookupCache m_Cache3 = this.getEntityOwner.m_Cache
		displayClass.getEntityOwner = getEntityOwner
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityCreator> getEntityCreator = this.getEntityCreator
		displayClass.getEntityOwner.m_Cache = m_Cache3
		Unity.Entities.LookupCache m_Cache4 = this.getEntityCreator.m_Cache
		displayClass.getEntityCreator = getEntityCreator
		displayClass.getEntityCreator.m_Cache = m_Cache4
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPrefabOnDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.SpawnPrefabOnDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPrefabOnDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.SpawnPrefabOnDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.SpawnPrefabOnDestroy spawnPrefabOnDestroy = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPrefabOnDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.SpawnPrefabOnDestroySystem componentSystem, ProjectM.SpawnPrefabOnDestroySystem/<>c__DisplayClass3_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(SpawnPrefabOnDestroySystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass3_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.EntityOwner>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_EntityOwner_0 = constant15
		this._ComponentDataFromEntity_EntityOwner_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Translation_1 = constant19
		this._ComponentDataFromEntity_Translation_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.LastTranslation> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.LastTranslation>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_LastTranslation_2 = constant23
		this._ComponentDataFromEntity_LastTranslation_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpellTarget> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.SpellTarget>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_SpellTarget_3 = constant25
		this._ComponentDataFromEntity_SpellTarget_3.m_Cache = m_Cache4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPrefabOnDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SpawnPrefabOnDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_000010BE$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPrefabOnDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SpawnPrefabOnDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.SpawnPrefabOnDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.SpawnPrefabOnDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


