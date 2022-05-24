Type: <>c__DisplayClass_SpawnSpawnChainSubScenePrefabs


	Generated Pseudocode:

	Declaring Type: ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnSpawnChainSubScenePrefabs
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.SubSceneSpawnChainPrefab& subScenePrefab)
		System.Int32 0 = 0
		System.Int64 local4 = 0 * 0x27D4EB2D

		System.Boolean boolean = local4.TryGetValue()

		if (boolean != False)

		    T item = local4.Item
		      = .

		    T item2 = local4.Item

		    T item3 = local4.Item

		    Unity.Entities.Entity entity = .Instantiate()

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    if (subScenePrefab.PrefabType == 1)

		        System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		        if (boolean2 == False)
                    goto INSN_181D106B5
                endif

		        ProjectM.SpawnChainData/SpawnChainConstants item4 = .Item

		        ProjectM.SpawnChainBlobAsset value = .Value

		        ProjectM.SpawnChainBlobAsset value2 = .Value
		        System.Int32 mainElementIndex = value2.MainElementIndex

		        ProjectM.SpawnChainBlobAsset/ChainElement item5 = value.Item

		        System.Double randomInitialSpawnChainElementElapsed = ProjectM.SpawnChainUtility.GetRandomInitialSpawnChainElementElapsed()

		        if (boolean2 > False)

		            System.Boolean boolean3 = .HasComponent()

		            if (boolean3 != False)

		                ProjectM.AutoChainInstanceData item6 = .Item
		            endif
                    
		            return

		            INSN_181D106B5:

		            System.String string = System.String.Format()

		            UnityEngine.Debug.LogWarning(string) //(Object message)
		        endif
                

		        System.String string2 = System.String.Format()

		        UnityEngine.Debug.LogError(string2) //(Object message)
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnSpawnChainSubScenePrefabs
	System.Void ReadFromDisplayClass(ProjectM.SubScenePrefabSpawnerSystem/<>c__DisplayClass9_0& displayClass)
		  = displayClass.
		this.spawnAccessors = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this. = 
		this.spawnCommandBuffer = spawnCommandBuffer
		ProjectM.ServerTime serverTime = displayClass.serverTime
		this.serverTime = serverTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnSpawnChainSubScenePrefabs
	System.Void WriteToDisplayClass(ProjectM.SubScenePrefabSpawnerSystem/<>c__DisplayClass9_0& displayClass)
		  = this.
		displayClass.spawnAccessors = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		displayClass. = 
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		ProjectM.ServerTime serverTime = this.serverTime
		displayClass.serverTime = serverTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnSpawnChainSubScenePrefabs
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnSpawnChainSubScenePrefabs/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnSpawnChainSubScenePrefabs
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnSpawnChainSubScenePrefabs/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.SubSceneSpawnChainPrefab subSceneSpawnChainPrefab = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnSpawnChainSubScenePrefabs
	System.Void ScheduleTimeInitialize(ProjectM.SubScenePrefabSpawnerSystem componentSystem, ProjectM.SubScenePrefabSpawnerSystem/<>c__DisplayClass9_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(SubScenePrefabSpawnerSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass9_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Translation_0 = constant16
		this._ComponentDataFromEntity_Translation_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Rotation_1 = constant20
		this._ComponentDataFromEntity_Rotation_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.StaticTransformIndex> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.StaticTransformIndex>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_StaticTransformIndex_2 = constant24
		this._ComponentDataFromEntity_StaticTransformIndex_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpawnChainData/SpawnChainConstants> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.SpawnChainData/SpawnChainConstants>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_SpawnChainConstants_3 = constant28
		this._ComponentDataFromEntity_SpawnChainConstants_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AutoChainInstanceData> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.AutoChainInstanceData>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_AutoChainInstanceData_4 = constant30
		this._ComponentDataFromEntity_AutoChainInstanceData_4.m_Cache = m_Cache5
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnSpawnChainSubScenePrefabs
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnSpawnChainSubScenePrefabs/ProjectM.RunWithoutJobSystem_00001B71$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnSpawnChainSubScenePrefabs
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnSpawnChainSubScenePrefabs <>c__DisplayClass_SpawnSpawnChainSubScenePrefabs = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnSpawnChainSubScenePrefabs>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnSpawnChainSubScenePrefabs>()
		return


