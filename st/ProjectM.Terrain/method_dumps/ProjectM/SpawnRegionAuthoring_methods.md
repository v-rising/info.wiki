Type: SpawnRegionAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		System.Boolean boolean = .AddComponent<ProjectM.PersistenceV2/StoreSubSceneEntity>(entity) //(Entity entity)

		..ctor()
		ProjectM.SpawnTableAsset spawnTable = this.SpawnTable
		ulong local10 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(spawnTable, local10) //(Object x, Object y)
		ulong local12 = 0

		if (boolean2 != False)
		    ProjectM.SpawnTableAsset spawnTable2 = this.SpawnTable
		    ProjectM.SpawnTableAsset/AssetEntry[] spawnGroupAssets = spawnTable2.SpawnGroupAssets

		    if (local12 < spawnGroupAssets.Length)
		        ProjectM.SpawnTableAsset/AssetEntry[] spawnGroupAssets2 = spawnTable2.SpawnGroupAssets
		        ProjectM.SpawnTableAsset/AssetEntry assetEntry = spawnGroupAssets2[local12]

		        if (assetEntry != 0)
		        else
		            ulong local18 = 0
		        endif
                
		        ProjectM.SpawnTableGroupAsset spawnGroup = assetEntry.SpawnGroup

		        System.Boolean boolean3 = this.TryConvertToSpawnGroup()

		        if (boolean3 == False)
                    goto INSN_181113EFA
                endif

		        .Add()

		        INSN_181113EFA:
		        ProjectM.SpawnTableAsset spawnTable3 = this.SpawnTable
		        local12 += 1
		    endif
            
		    ProjectM.SpawnTableAsset/LocalGroupEntry[] internalSpawnGroups = spawnTable2.InternalSpawnGroups

		    if (local12 >= internalSpawnGroups.Length)
                goto INSN_181113FE8
            endif
		    ProjectM.SpawnTableAsset/LocalGroupEntry[] internalSpawnGroups2 = spawnTable2.InternalSpawnGroups
		    ProjectM.SpawnTableAsset/LocalGroupEntry localGroupEntry = internalSpawnGroups2[local12]

		    if (localGroupEntry == 0)
                goto INSN_181113F7A
            endif

		    INSN_181113F7A:
		    ulong local27 = 0

		    if (localGroupEntry == 0)
                goto INSN_181113F88
            endif

		    INSN_181113F88:

		    System.Boolean boolean4 = this.TryConvertToSpawnGroup()

		    if (boolean4 == False)
                goto INSN_181113FCE
            endif

		    .Add()

		    INSN_181113FCE:
		    ProjectM.SpawnTableAsset spawnTable4 = this.SpawnTable
		    local12 += 1

		    if (spawnTable4 != 0)
                goto INSN_181113F30
            endif
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.SpawnGroupBuffer> dynamicBuffer = spawnTable.AddBuffer<ProjectM.SpawnGroupBuffer>(local10) //(Entity entity)

		    System.Int32 length = .Length

		    if (length > 0)

		        T item = .Item
		          = .

		        System.Int32 int32 = .Add()
		        local12 += 1

		        System.Int32 length2 = .Length
		    endif
            

		    .Dispose()
		    System.Int64 local37 = 1
		    ulong local38 = 0

		    ProjectM.SpawnPointAuthoring[] componentsInChildren = base.GetComponentsInChildren<ProjectM.SpawnPointAuthoring>(local37) //(Boolean includeInactive)

		    Unity.Entities.DynamicBuffer`1<ProjectM.SpawnPointBuffer> dynamicBuffer2 = this.AddBuffer<ProjectM.SpawnPointBuffer>()
		    System.Int32 length3 = componentsInChildren.Length

		    if (local12 >= length3)
                goto INSN_181114301
            endif
		    ProjectM.SpawnPointAuthoring spawnPointAuthoring = componentsInChildren[local12]
		    ulong local44 = 0

		    System.Boolean boolean5 = UnityEngine.Object.op_Equality(spawnPointAuthoring, local44) //(Object x, Object y)

		    if (boolean5 != False)
                goto INSN_1811142F8
            endif
		    ProjectM.SpawnPointAuthoring spawnPointAuthoring2 = componentsInChildren[local12]

		    UnityEngine.Transform transform = spawnPointAuthoring2.transform

		    UnityEngine.Vector3 position = spawnPointAuthoring2.position
		    System.Single single = position.z

		    [instruction error - managed method being called is null]
		    System.Single single2 = position.z

		    UnityEngine.Quaternion rotation = single.rotation

		    [instruction error - managed method being called is null]

		    System.Int32 int322 = .Add(transform) //(T elem)

		    if (local38 == 0)
                goto INSN_18111429C
            endif

		    [instruction error - managed method being called is null]
		      = int322.

		    .Encapsulate()
		    local12 += 1

		    INSN_18111429C:

		    [instruction error - managed method being called is null]
		      = int322.

		    UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		    local12..ctor()

		    INSN_1811142F8:
		    local12 += 1

		    INSN_181114301:
		    ProjectM.SpawnTableAsset spawnTable5 = this.SpawnTable
		    ProjectM.UnitRespawnSettings respawnTimer = spawnTable5.RespawnTimer
		    ulong local68 = 0

		    System.Boolean boolean6 = UnityEngine.Object.op_Equality(respawnTimer, local68) //(Object x, Object y)

		    if (boolean6 != False)
                goto INSN_181114384
            endif
		    ProjectM.SpawnTableAsset spawnTable6 = this.SpawnTable
		    ProjectM.UnitRespawnSettings respawnTimer2 = spawnTable6.RespawnTimer

		    INSN_181114384:

		    UnityEngine.GameObject gameObject = base.gameObject

		    System.String name = gameObject.name
		    ulong local78 = 0

		    System.String string = System.String.Concat("Failed to fetch SpawnTable. RespawnTimer on ", name) //(String str0, String str1)

		    UnityEngine.Debug.LogError(string) //(Object message)

		    System.Int32 length4 = string.Length
		    ProjectM.SpawnDensityMode spawnMode = this.SpawnMode

		    if (spawnMode == 0)
                goto INSN_181114419
            endif

		    if (spawnMode != 1)
                goto INSN_18111473C
            endif
		    System.Single local84 =  * this.SpawnDensity_SpawnPointRatio

		    INSN_181114419:
		    System.Int32 spawnDensity_FixedAmount = this.SpawnDensity_FixedAmount
		    ulong local87 = 0

		    System.Boolean boolean7 = spawnMode.AddComponentData<ProjectM.SpawnRegion>(entity, local78) //(Entity entity, T componentData)

		    Unity.Entities.DynamicBuffer`1<ProjectM.SpawnRegionSpawnSlotEntry> dynamicBuffer3 = spawnMode.AddBuffer<ProjectM.SpawnRegionSpawnSlotEntry>(entity) //(Entity entity)

		    if (spawnDensity_FixedAmount <= 0)
                goto INSN_1811144EC
            endif

		    System.Int32 int323 = spawnMode.Add(entity) //(T elem)

		    if (spawnDensity_FixedAmount != 0)
                goto INSN_1811144B0
            endif

		    INSN_1811144EC:

		    [instruction error - managed method being called is null]
		    ulong local93 = 0
		      = int323.

		    [instruction error - managed method being called is null]
		      = int323.
		    Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity

		    Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.float4x4.TRS()

		    .SetComponentData<Unity.Transforms.LocalToWorld>(entity, local93) //(Entity entity, T componentData)

		    System.Boolean boolean8 = .HasComponent<Unity.Transforms.Translation>(entity) //(Entity entity)

		    if (boolean8 == False)
                goto INSN_18111468C
            endif

		    [instruction error - managed method being called is null]
		      = boolean8.

		    [instruction error - managed method being called is null]
		      = boolean8.

		    .SetComponentData<Unity.Transforms.Translation>()

		    INSN_18111468C:

		    System.Boolean boolean9 = .AddComponent<ProjectM.DisableWhenNoPlayersInRange>(entity) //(Entity entity)

		    Unity.Entities.DynamicBuffer`1<ProjectM.SpawnRegion_ActiveEntities> dynamicBuffer4 = .AddBuffer<ProjectM.SpawnRegion_ActiveEntities>(entity) //(Entity entity)
		    return
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionAuthoring
	System.Boolean TryConvertToSpawnGroup(Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem, ProjectM.SpawnTableGroupData spawnGroup, System.Single groupRatio, ProjectM.SpawnGroupBuffer& spawnGroupEntry)
		ulong local6 = 0

		if (spawnGroup != 0)

		    if (spawnGroup != 0)
		        ProjectM.SpawnTableGroupData/Entry[] spawnTable = spawnGroup.SpawnTable

		        if (spawnTable != 0)
		            System.Int32 length = spawnTable.Length
		            ulong local10 = 0

		            ..ctor(length) //(T value)
		            System.Int32 3 = 3

		            ..ctor(3) //(Allocator allocator)
		            ProjectM.SpawnTableGroupData/Entry[] spawnTable2 = spawnGroup.SpawnTable
		            System.Int32 length2 = spawnTable2.Length

		            if (local10 < length2)
		                ProjectM.SpawnTableGroupData/Entry entry = spawnTable2[local10]
		                ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent> entryPrefab = entry.EntryPrefab

		                System.Boolean isReferenceSet = entryPrefab.IsReferenceSet

		                if (isReferenceSet != False)

		                    if (entry.OverrideSpawnBlockingRadius == False)
		                    else
		                    endif
                            
		                    ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent> entryPrefab2 = entry.EntryPrefab
		                    ulong local21 = 0

		                    ProjectM.PrefabGUID prefabGUID = entryPrefab2.GetPrefabGUID()

		                    entryPrefab2.Add(local21) //(T& value)
		                endif
                        
		                local10 += 1
		            endif
                    

		            System.Int32 length3 = local10.Length

		            if (length3 == 0)
                        goto INSN_181114BEA
                    endif

		            if (length3 == 0)
                        goto INSN_181114BEA
                    endif

		            Unity.Entities.Entity entity = conversionSystem.CreateAdditionalEntity(this) //(Component component)

		            System.Boolean boolean = conversionSystem.AddComponent<ProjectM.PersistenceV2/StoreSubSceneEntity>(entity) //(Entity entity)

		            Unity.Entities.DynamicBuffer`1<ProjectM.SpawnGroup_SpawnTableBuffer> dynamicBuffer = conversionSystem.AddBuffer<ProjectM.SpawnGroup_SpawnTableBuffer>(entity) //(Entity entity)

		            Unity.Collections.NativeArray`1<T> nativeArray = Unity.Collections.NativeList`1.op_Implicit()

		            conversionSystem.AddRange()

		            conversionSystem.Dispose()

		            System.Boolean boolean2 = conversionSystem.AddComponentData<ProjectM.SpawnGroupData>()
		            boolean2. = 
		            boolean2.m_value = entity
		            return True

		            INSN_181114BEA:
		        endif
                
		        ulong local33 = 0
		        local6.m_value = local33
		        local6. = local33
		        throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionAuthoring
	System.Int32 GetTargetActiveSpawnPointCount(System.Int32 spawnPointCount)
		ProjectM.SpawnDensityMode spawnMode = this.SpawnMode

		if (spawnMode != 0)

		    if (spawnMode == 1)
		        System.Single local4 =  * this.SpawnDensity_SpawnPointRatio
		        return spawnMode
		    endif
            
		    System.Int32 spawnDensity_FixedAmount = this.SpawnDensity_FixedAmount
		    return spawnDensity_FixedAmount
		endif
        
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		spawnMode.value__ = constant5
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionAuthoring
	System.Void ProjectM.Shared.IChunkSummaryDataSource.FillTree(ProjectM.Shared.ChunkSummaryBuilder summary)



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionAuthoring
	System.Void .ctor()
		this.SpawnMode = 1
		this.SpawnDensity_SpawnPointRatio = 1

		base..ctor()
		return


