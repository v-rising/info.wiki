Type: GlobalPatrolsAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.GlobalPatrolsAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0
		ulong local8 = 0
		System.Int32 92 = 92
		System.Int32 120 = 120
		ulong local11 = 0

		UnityEngine.GameObject gameObject = base.gameObject

		UnityEngine.Transform transform = gameObject.transform

		UnityEngine.Transform parent = transform.parent

		if (parent != 0)

		    ProjectM.Terrain.WorldDataAuthoring component = parent.GetComponent<ProjectM.Terrain.WorldDataAuthoring>()
		else
		endif
        
		ulong local20 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(local5, local20) //(Object x, Object y)

		if (boolean != False)
            goto INSN_1832E56BD
        endif

		UnityEngine.GameObject gameObject2 = base.gameObject

		conversionSystem.DeclareLinkedEntityGroup(gameObject2) //(GameObject gameObject)

		System.Boolean boolean2 = .RemoveComponent<Unity.Transforms.Parent>(entity) //(Entity entity)
		  = local5.

		System.Boolean boolean3 = .AddComponent<ProjectM.PersistenceV2/StoreSubSceneEntity>(entity) //(Entity entity)

		System.Boolean boolean4 = UnityEngine.Object.op_Equality()

		if (boolean4 != False)
            goto INSN_1832E5668
        endif

		..ctor()
		ulong local31 = 0

		Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()
		System.UInt32 local33 = random.state
		ulong local34 = 0
		  = conversionSystem.
		  = local5.

		if (local5 >= random)
            goto INSN_1832E544F
        endif
		ulong local36 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = local5.

		if ( <= 1)
            goto INSN_1832E53FC
        endif

		if (local5 >= )
            goto INSN_1832E5435
        endif

		if (local5 >= )
            goto INSN_1832E53ED
        endif

		Unity.Entities.Entity entity = .CreateAdditionalEntity()

		System.Boolean boolean5 = .AddComponent<ProjectM.PersistenceV2/StoreSubSceneEntity>(entity) //(Entity entity)

		Unity.Entities.DynamicBuffer`1<ProjectM.FormationOffsetBuffer> dynamicBuffer = .AddBuffer<ProjectM.FormationOffsetBuffer>()
		  = local5.

		ProjectM.PrefabGuidComponent assetInEditor = .GetAssetInEditor()
		  = local5.

		ProjectM.UnitCompositionAuthoring assetInEditor2 = .GetAssetInEditor()

		.Add()
		  = local5.

		System.Boolean boolean6 = UnityEngine.Object.op_Equality()

		if (boolean6 == False)
            goto INSN_1832E4247
        endif
		ulong local48 = 0

		System.Boolean boolean7 = UnityEngine.Object.op_Inequality(assetInEditor2, local48) //(Object x, Object y)

		if (boolean7 == False)
            goto INSN_1832E4247
        endif
		ProjectM.UnitFormationAuthoring defaultFormation = assetInEditor2.DefaultFormation

		INSN_1832E4247:
		ulong local52 = 0

		System.Boolean boolean8 = UnityEngine.Object.op_Equality(defaultFormation, local52) //(Object x, Object y)

		if (boolean8 != False)
            goto INSN_1832E536F
        endif

		ProjectM.UnitFormationFollowAuthoring[] componentsInChildren = defaultFormation.GetComponentsInChildren<ProjectM.UnitFormationFollowAuthoring>()
		ulong local55 = 0

		if (local55 >= componentsInChildren.Length)
            goto INSN_1832E44B6
        endif
		ProjectM.UnitFormationFollowAuthoring unitFormationFollowAuthoring = componentsInChildren[local55]

		UnityEngine.Transform transform2 = unitFormationFollowAuthoring.transform

		UnityEngine.Vector3 localPosition = .localPosition
		System.Single single = localPosition.z
		Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity
		ulong local64 = 0
		ulong local66 = 0

		System.Boolean boolean9 = UnityEngine.Object.op_Inequality(unitFormationFollowAuthoring, local66) //(Object x, Object y)

		if (boolean9 == False)
            goto INSN_1832E4463
        endif
		UnityEngine.GameObject followObject = unitFormationFollowAuthoring.FollowObject
		ulong local70 = 0

		System.Boolean boolean10 = UnityEngine.Object.op_Inequality(followObject, local70) //(Object x, Object y)

		if (boolean10 == False)
            goto INSN_1832E445F
        endif
		ulong local72 = 0

		while (local72 < componentsInChildren.Length)
		    ProjectM.UnitFormationFollowAuthoring unitFormationFollowAuthoring2 = componentsInChildren[local72]

		    UnityEngine.GameObject gameObject3 = unitFormationFollowAuthoring2.gameObject
		    UnityEngine.GameObject followObject2 = unitFormationFollowAuthoring.FollowObject

		    System.Boolean boolean11 = UnityEngine.Object.op_Inequality(gameObject3, followObject2) //(Object x, Object y)

		    if (boolean11 != False)
		        local72 += 1
		    endwhile
            
		    goto INSN_1832E445F
            

		    INSN_1832E445F:

		    INSN_1832E4463:

		    System.Int32 int32 = .Add(local8) //(T elem)
		    local55 += 1

		    INSN_1832E44B6:
		    ulong local80 = 0

		    [instruction error - managed method being called is null]
		    ulong local82 = 0

		    System.Boolean boolean12 = UnityEngine.Object.op_Inequality(assetInEditor2, local82) //(Object x, Object y)

		    if (boolean12 != False)
                goto INSN_1832E483A
            endif
		    ulong local85 = 0

		    System.Boolean boolean13 = UnityEngine.Object.op_Inequality(assetInEditor, local85) //(Object x, Object y)

		    if (boolean13 == False)
                goto INSN_1832E49F8
            endif

		    System.Boolean boolean14 = .HasComponent<ProjectM.UnitCompositionGroupEntry>(entity) //(Entity entity)

		    if (boolean14 != False)
                goto INSN_1832E4574
            endif

		    Unity.Entities.DynamicBuffer`1<ProjectM.UnitCompositionGroupEntry> dynamicBuffer2 = .AddBuffer<ProjectM.UnitCompositionGroupEntry>()

		    INSN_1832E4574:

		    System.Boolean boolean15 = .HasComponent<ProjectM.UnitCompositionGroupUnitEntry>(entity) //(Entity entity)

		    if (boolean15 != False)
                goto INSN_1832E45AE
            endif

		    Unity.Entities.DynamicBuffer`1<ProjectM.UnitCompositionGroupUnitEntry> dynamicBuffer3 = .AddBuffer<ProjectM.UnitCompositionGroupUnitEntry>()

		    INSN_1832E45AE:

		    Unity.Entities.DynamicBuffer`1<ProjectM.UnitCompositionGroupUnitEntry> buffer = .GetBuffer<ProjectM.UnitCompositionGroupUnitEntry>()

		    System.Int32 length = .Length

		    System.Int32 count = assetInEditor.Count

		    System.Boolean boolean16 = assetInEditor.TryGetComponent<ProjectM.VBloodUnitTagComponent>(local5) //(T& component)

		    if (boolean16 != False)
                goto INSN_1832E4630
            endif
		    ulong local97 = 0

		    [instruction error - managed method being called is null]

		    INSN_1832E4630:
		      = local5.

		    [instruction error - managed method being called is null]

		    System.Int32 int322 = .Add()

		    if (count == 0)
                goto INSN_1832E46B5
            endif

		    System.Boolean boolean17 = .AddComponentData<ProjectM.VBloodUnitSpawnSource>(entity, local5) //(Entity entity, T componentData)

		    INSN_1832E46B5:

		    Unity.Entities.DynamicBuffer`1<ProjectM.UnitCompositionGroupEntry> dynamicBuffer4 = .AddBuffer<ProjectM.UnitCompositionGroupEntry>()

		    System.Int32 length2 = .Length
		    ulong local106 = 0
		      = local5.

		    System.Boolean boolean18 = UnityEngine.Object.op_Inequality()

		    if (boolean18 == False)
                goto INSN_1832E476B
            endif
		      = local5.
		      = length.

		    INSN_1832E476B:
		    ulong local110 = 0
		    ulong local112 = 0

		    System.Boolean boolean19 = UnityEngine.Object.op_Inequality(local110, local112) //(Object x, Object y)

		    if (boolean19 == False)
                goto INSN_1832E47B7
            endif

		    [instruction error - managed method being called is null]

		    INSN_1832E47B7:

		    System.Int32 int323 = .Add()

		    System.Boolean boolean20 = assetInEditor.TryGetComponent<ProjectM.UnitRespawnTimeAuthoring>(local5) //(T& component)

		    if (boolean20 == False)
                goto INSN_1832E49FD
            endif
		      = local5.
		      = local5.
		      = local5.

		    INSN_1832E483A:
		      = local5.

		    System.Boolean boolean21 = UnityEngine.Object.op_Inequality()

		    if (boolean21 == False)
                goto INSN_1832E4896
            endif
		      = local5.
		      = boolean21.

		    INSN_1832E4896:

		    ProjectM.UnitCompositionId unitCompositionId = assetInEditor.Convert()
		    System.Int32 local124 = unitCompositionId.Id
		    System.Int32 _GuidHash = assetInEditor._GuidHash
		      = _GuidHash.
		      = _GuidHash.

		    Unity.Entities.DynamicBuffer`1<ProjectM.UnitCompositionGroupUnitEntry> buffer2 = .GetBuffer<ProjectM.UnitCompositionGroupUnitEntry>()
		    System.Collections.Generic.List`1<System.Int32> list = new System.Collections.Generic.List`1<System.Int32>()

		    list..ctor()
		    ulong local129 = 0

		    System.Int32 length3 = .Length

		    if (local129 >= length3)
                goto INSN_1832E4995
            endif

		    T item = .Item

		    if (constant271 == 0)
                goto INSN_1832E4990
            endif

		    list.Add(local129) //(T item)

		    INSN_1832E4990:
		    local129 += 1

		    INSN_1832E4995:
		    System.Int32 _size = list._size

		    if (_size <= 0)
                goto INSN_1832E49F8
            endif

		    if (_size != 0)
                goto INSN_1832E49AF
            endif
		    ulong local133 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    INSN_1832E49AF:
		    T[] _items = list._items
		    T local135 = _items[0]

		    T item2 = .Item
		      = .

		    System.Boolean boolean22 = .AddComponentData<ProjectM.VBloodUnitSpawnSource>()

		    INSN_1832E49F8:

		    INSN_1832E49FD:
		    ulong local140 = 0
		      = local5.

		    System.Boolean boolean23 = UnityEngine.Object.op_Inequality()

		    if (boolean23 == False)
                goto INSN_1832E4AA9
            endif
		      = local5.

		    ProjectM.PrefabGUID prefabGuid = local124.PrefabGuid

		    INSN_1832E4AA9:
		    ulong local147 = 0
		    ulong local151 = 0

		    System.Boolean boolean24 = .AddComponentData<ProjectM.UnitCompositionSpawner>()

		    Unity.Entities.DynamicBuffer`1<ProjectM.UnitCompositionActiveUnit> dynamicBuffer5 = .AddBuffer<ProjectM.UnitCompositionActiveUnit>()

		    if ( > 0)
                goto INSN_1832E4C18
            endif
		    ulong local157 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    INSN_1832E4C18:
		      = local124.
		      = dynamicBuffer5.
		      = local124.

		    [instruction error - managed method being called is null]
		    Unity.Entities.Conversion.GameObjectConversionMappingSystem m_MappingSystem = conversionSystem.m_MappingSystem
		      = local124.
		    Unity.Entities.EntityQueryCache m_EntityQueryCache = conversionSystem.m_EntityQueryCache
		    m_EntityQueryCache += constant295

		    [instruction error - managed method being called is null]
		    System.UInt32[] m_CacheHashes = m_EntityQueryCache.m_CacheHashes
		      = m_EntityQueryCache.
		      = m_EntityQueryCache.

		    Unity.Mathematics.float3 position = MathExtensions.GetPosition()
		    System.Single single2 = position.z

		    System.Boolean boolean25 = .AddComponentData<Unity.Transforms.Translation>()
		    Unity.Mathematics.quaternion identity2 = Unity.Mathematics.quaternion.identity

		    System.Boolean boolean26 = .AddComponentData<Unity.Transforms.Rotation>()
		      = local5.
		    System.Boolean local172 = constant322 == 1

		    if (constant322 != 3)
                goto INSN_1832E4DA4
            endif
		    local33 += local33

		    INSN_1832E4DA4:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.GlobalPatrolsAuthoring
	System.Void .ctor()

		base..ctor()
		return


