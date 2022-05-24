Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.BuffAimPreviewSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.BuffAimPreview& aimPreview)

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    ProjectM.EntityOwner item = .Item
		endif
        

		if (aimPreview.ShowForNonLocal != False)
            goto INSN_181CD6E30
        endif

		Unity.Entities.EntityManager entityManager = .EntityManager

		System.Boolean boolean2 = .HasComponent<ProjectM.Network.LocalControlled>(entity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_181CD6FEC
        endif

		INSN_181CD6E30:

		Unity.Entities.EntityManager entityManager2 = .EntityManager
		Unity.Entities.Entity aimPreviewInstance = aimPreview.AimPreviewInstance
		ulong local12 = 0

		System.Boolean boolean3 = .Exists(aimPreviewInstance) //(Entity entity)

		if (boolean3 != False)
            goto INSN_181CD6FEC
        endif

		System.Boolean boolean4 = .TryGetValue()

		if (boolean4 == False)
            goto INSN_181CD6FE7
        endif

		[instruction error - managed method being called is null]

		if (boolean4 != False)
            goto INSN_181CD6EBA
        endif
		ProjectM.PrefabGUID dataSourceGuid = aimPreview.DataSourceGuid

		System.Boolean boolean5 = .TryGetValue(dataSourceGuid, local12) //(TKey key, TValue& item)

		INSN_181CD6EBA:
		ulong local18 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (boolean5 == False)
            goto INSN_181CD6F17
        endif

		System.Boolean boolean6 = .HasComponent(entity) //(Entity entity)

		if (boolean6 == False)
            goto INSN_181CD6F17
        endif

		ProjectM.SpawnPrefabOnDestroy item2 = .Item
		ProjectM.PrefabGUID local22 = item2.SpawnPrefab

		System.Boolean boolean7 = .TryGetValue()

		INSN_181CD6F17:
		ulong local24 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (boolean7 != False)
            goto INSN_181CD6FE7
        endif

		Unity.Entities.Entity entity = .Instantiate()
		ulong local29 = 0

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		.SetComponent<ProjectM.BuffAimPreview>(entity, local29) //(Entity e, T component)

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		.SetComponent<ProjectM.BuffAimPreview>()

		.SetComponent<ProjectM.BuffAimPreview>()

		INSN_181CD6FE7:

		INSN_181CD6FEC:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.BuffAimPreviewSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.BuffAimPreviewSpawnSystem/<>c__DisplayClass3_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.BuffAimPreviewSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.BuffAimPreviewSpawnSystem/<>c__DisplayClass3_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.prefabLookupMap = prefabLookupMap
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.BuffAimPreviewSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.BuffAimPreviewSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.BuffAimPreviewSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.BuffAimPreviewSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.BuffAimPreview buffAimPreview = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.BuffAimPreviewSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.BuffAimPreviewSpawnSystem componentSystem, ProjectM.Gameplay.Systems.BuffAimPreviewSpawnSystem/<>c__DisplayClass3_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(BuffAimPreviewSpawnSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass3_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.EntityOwner>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_EntityOwner_0 = constant13
		this._ComponentDataFromEntity_EntityOwner_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpawnPrefabOnDestroy> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.SpawnPrefabOnDestroy>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_SpawnPrefabOnDestroy_1 = constant15
		this._ComponentDataFromEntity_SpawnPrefabOnDestroy_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.BuffAimPreviewSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.BuffAimPreviewSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.BuffAimPreviewSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.BuffAimPreviewSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


