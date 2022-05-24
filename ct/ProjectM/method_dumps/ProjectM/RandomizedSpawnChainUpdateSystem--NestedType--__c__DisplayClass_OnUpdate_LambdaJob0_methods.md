Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.RandomizedSpawnChain& randomizedSpawnChain, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation, ProjectM.StaticTransformIndex& staticTransformIndex)
		Unity.Entities.Entity spawnChainInstance = randomizedSpawnChain.SpawnChainInstance
		ulong local7 = 0
		ulong local8 = 0

		System.Boolean boolean = .HasComponent(spawnChainInstance) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.BlobAssetReference`1<T> null = Unity.Entities.BlobAssetReference`1.Null

		    System.Boolean boolean2 = this.TryGetValue()

		    if (boolean2 != False)

		        System.Boolean boolean3 = .HasComponent(local7) //(Entity entity)

		        if (boolean3 != False)

		            ProjectM.RandomizedSpawnChainSettings item = .Item
		        endif
                

		        System.Boolean isCreated = .IsCreated

		        if (isCreated == False)
                    goto INSN_181A360BB
                endif

		        ProjectM.RandomizedSpawnChainSettingsBlobAsset value = .Value

		        if ( == local7)
                    goto INSN_181A360B3
                endif
		        Unity.Mathematics.Random random = randomizedSpawnChain.Random
		        ulong local19 = 0
		        System.UInt32 local20 = random.state
		        ulong local21 = 0
		        randomizedSpawnChain.Random = local20

		        if ( <= local7)
                    goto INSN_181A35B96
                endif

		        ProjectM.RandomizedSpawnChainSettingsBlobAsset/Group item2 = value.Item

		        if (local21 >= )
                    goto INSN_181A35B96
                endif
		        local7 += 1

		        INSN_181A35B96:

		        ProjectM.RandomizedSpawnChainSettingsBlobAsset/Group item3 = value.Item

		        if ( == local7)
                    goto INSN_181A36092
                endif
		        Unity.Mathematics.Random random2 = randomizedSpawnChain.Random
		        System.UInt32 local26 = random2.state
		        randomizedSpawnChain.Random = local26

		        if ( <= local7)
                    goto INSN_181A35C32
                endif

		        ProjectM.RandomizedSpawnChainSettingsBlobAsset/SpawnChain item4 = item3.Item

		        if (local19 >= local21)
                    goto INSN_181A35C32
                endif
		        local7 += 1

		        INSN_181A35C32:
		        randomizedSpawnChain.LastChildSurplusAutoChainTime = local7

		        ProjectM.RandomizedSpawnChainSettingsBlobAsset/SpawnChain item5 = item3.Item

		        System.Boolean boolean4 = this.TryGetValue()

		        if (boolean4 == False)
                    goto INSN_181A36092
                endif

		        Unity.Entities.Entity entity = .Instantiate()
		          = entity.

		        .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        [instruction error - managed method being called is null]

		        .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        [instruction error - managed method being called is null]

		        .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        [instruction error - managed method being called is null]

		        ProjectM.SpawnChainData/SpawnChainConstants item6 = .Item

		        ProjectM.SpawnChainData/SpawnChainInstance item7 = .Item
		        ulong local41 = 0
		        ulong local42 = 0

		        Unity.Entities.BlobAssetReference`1<T> null2 = Unity.Entities.BlobAssetReference`1.Null

		        .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        [instruction error - managed method being called is null]
		        ulong local46 = 0

		        System.Boolean boolean5 = ProjectM.SpawnChainUtility.TryCalculateDurationUntilMainElement()

		        if (boolean5 == False)
                    goto INSN_181A35E38
                endif

		        if (boolean5 <= False)
                    goto INSN_181A35E38
                endif

		        INSN_181A35E38:

		        System.Boolean boolean6 = .HasComponent()

		        if (boolean6 == False)
                    goto INSN_181A35EE1
                endif

		        ProjectM.SpawnChainBlobAsset value2 = .Value

		        if ( <= local41)
                    goto INSN_181A35EE1
                endif

		        ProjectM.SpawnChainBlobAsset value3 = .Value
		        ulong local52 = 0

		        ProjectM.SpawnChainBlobAsset/ChainElement item8 = value3.Item
		          = item8.
		        System.Boolean useAutoTransition = item8.UseAutoTransition

		        ProjectM.AutoChainInstanceData autoChainInstanceData = ProjectM.SpawnChainUtility.CreateAutoChainData()

		        INSN_181A35EE1:

		        if (this.spawnChainDebugEnabled == local41)
                    goto INSN_181A36092
                endif

		        System.String string = System.String.Format("RandomizedSpawnChain Spawning new child - Original surplus duration was {0} but was capped at {1} to reach main element", autoChainInstanceData, local58) //(String format, Object arg0, Object arg1)
		        randomizedSpawnChain.Initialized = True

		        ProjectM.SpawnChainBlobAsset value4 = .Value

		        ProjectM.SpawnChainBlobAsset value5 = .Value
		        System.Int32 mainElementIndex = value5.MainElementIndex

		        ProjectM.SpawnChainBlobAsset/ChainElement item9 = value4.Item

		        System.Double randomInitialSpawnChainElementElapsed = ProjectM.SpawnChainUtility.GetRandomInitialSpawnChainElementElapsed()

		        System.Boolean boolean7 = .HasComponent()

		        if (boolean7 == False)
                    goto INSN_181A36092
                endif

		        ProjectM.AutoChainInstanceData item10 = .Item

		        if (item9.UseAutoTransition != False)
                    goto INSN_181A35FF6
                endif

		        INSN_181A35FF6:

		        if (this.spawnChainDebugEnabled == False)
                    goto INSN_181A36092
                endif

		        System.String string2 = System.String.Format("RandomizedSpawnChain Spawning first child - Starting main element duration at {0} out of {1} seconds", local69, local71) //(String format, Object arg0, Object arg1)

		        UnityEngine.Debug.Log(string2) //(Object message)

		        INSN_181A36092:

		        INSN_181A360B3:

		        INSN_181A360BB:
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.RandomizedSpawnChainUpdateSystem/<>c__DisplayClass6_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		System.Double serverElapsedSeconds = displayClass.serverElapsedSeconds
		this.serverElapsedSeconds = serverElapsedSeconds
		System.Boolean spawnChainDebugEnabled = displayClass.spawnChainDebugEnabled
		this.prefabLookupMap = prefabLookupMap
		this.spawnChainDebugEnabled = spawnChainDebugEnabled
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.RandomizedSpawnChainUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Translation> runtime_translation = runtimes.runtime_translation
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.RandomizedSpawnChainUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.RandomizedSpawnChain randomizedSpawnChain = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)

		    ProjectM.StaticTransformIndex staticTransformIndex = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.RandomizedSpawnChainUpdateSystem componentSystem, ProjectM.RandomizedSpawnChainUpdateSystem/<>c__DisplayClass6_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(RandomizedSpawnChainUpdateSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass6_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_0 = constant16
		this._ComponentDataFromEntity_PrefabGUID_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.RandomizedSpawnChainSettings> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.RandomizedSpawnChainSettings>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_RandomizedSpawnChainSettings_1 = constant20
		this._ComponentDataFromEntity_RandomizedSpawnChainSettings_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpawnChainData/SpawnChainConstants> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.SpawnChainData/SpawnChainConstants>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_SpawnChainConstants_2 = constant24
		this._ComponentDataFromEntity_SpawnChainConstants_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpawnChainData/SpawnChainInstance> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.SpawnChainData/SpawnChainInstance>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_SpawnChainInstance_3 = constant28
		this._ComponentDataFromEntity_SpawnChainInstance_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AutoChainInstanceData> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.AutoChainInstanceData>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_AutoChainInstanceData_4 = constant30
		this._ComponentDataFromEntity_AutoChainInstanceData_4.m_Cache = m_Cache5
		return
		throw new System.NullReferenceException()


