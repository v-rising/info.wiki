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
            goto INSN_18181622D
        endif

		UnityEngine.GameObject gameObject2 = base.gameObject

		conversionSystem.DeclareLinkedEntityGroup(gameObject2) //(GameObject gameObject)

		System.Boolean boolean2 = .RemoveComponent<Unity.Transforms.Parent>(entity) //(Entity entity)
		  = local5.

		System.Boolean boolean3 = .AddComponent<ProjectM.PersistenceV2/StoreSubSceneEntity>(entity) //(Entity entity)

		System.Boolean boolean4 = UnityEngine.Object.op_Equality()

		if (boolean4 != False)
            goto INSN_1818161D8
        endif

		..ctor()
		ulong local31 = 0

		Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()
		System.UInt32 local33 = random.state
		ulong local34 = 0
		  = conversionSystem.
		  = local5.

		if (local5 >= random)
            goto INSN_181815FBF
        endif
		ulong local36 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = local5.

		if ( <= 1)
            goto INSN_181815F6C
        endif

		if (local5 >= )
            goto INSN_181815FA5
        endif

		if (local5 >= )
            goto INSN_181815F5D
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
            goto INSN_181814DB7
        endif
		ulong local48 = 0

		System.Boolean boolean7 = UnityEngine.Object.op_Inequality(assetInEditor2, local48) //(Object x, Object y)

		if (boolean7 == False)
            goto INSN_181814DB7
        endif
		ProjectM.UnitFormationAuthoring defaultFormation = assetInEditor2.DefaultFormation

		INSN_181814DB7:
		ulong local52 = 0

		System.Boolean boolean8 = UnityEngine.Object.op_Equality(defaultFormation, local52) //(Object x, Object y)

		if (boolean8 != False)
            goto INSN_181815EDF
        endif

		ProjectM.UnitFormationFollowAuthoring[] componentsInChildren = defaultFormation.GetComponentsInChildren<ProjectM.UnitFormationFollowAuthoring>()
		ulong local55 = 0

		if (local55 >= componentsInChildren.Length)
            goto INSN_181815026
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
            goto INSN_181814FD3
        endif
		UnityEngine.GameObject followObject = unitFormationFollowAuthoring.FollowObject
		ulong local70 = 0

		System.Boolean boolean10 = UnityEngine.Object.op_Inequality(followObject, local70) //(Object x, Object y)

		if (boolean10 == False)
            goto INSN_181814FCF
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
            
		    goto INSN_181814FCF
            

		    INSN_181814FCF:

		    INSN_181814FD3:

		    System.Int32 int32 = .Add(local8) //(T elem)
		    local55 += 1

		    INSN_181815026:
		    ulong local80 = 0

		    [instruction error - managed method being called is null]
		    ulong local82 = 0

		    System.Boolean boolean12 = UnityEngine.Object.op_Inequality(assetInEditor2, local82) //(Object x, Object y)

		    if (boolean12 != False)
                goto INSN_1818153AA
            endif
		    ulong local85 = 0

		    System.Boolean boolean13 = UnityEngine.Object.op_Inequality(assetInEditor, local85) //(Object x, Object y)

		    if (boolean13 == False)
                goto INSN_181815568
            endif

		    System.Boolean boolean14 = .HasComponent<ProjectM.UnitCompositionGroupEntry>(entity) //(Entity entity)

		    if (boolean14 != False)
                goto INSN_1818150E4
            endif

		    Unity.Entities.DynamicBuffer`1<ProjectM.UnitCompositionGroupEntry> dynamicBuffer2 = .AddBuffer<ProjectM.UnitCompositionGroupEntry>()

		    INSN_1818150E4:

		    System.Boolean boolean15 = .HasComponent<ProjectM.UnitCompositionGroupUnitEntry>(entity) //(Entity entity)

		    if (boolean15 != False)
                goto INSN_18181511E
            endif

		    Unity.Entities.DynamicBuffer`1<ProjectM.UnitCompositionGroupUnitEntry> dynamicBuffer3 = .AddBuffer<ProjectM.UnitCompositionGroupUnitEntry>()

		    INSN_18181511E:

		    Unity.Entities.DynamicBuffer`1<ProjectM.UnitCompositionGroupUnitEntry> buffer = .GetBuffer<ProjectM.UnitCompositionGroupUnitEntry>()

		    System.Int32 length = .Length

		    System.Int32 count = assetInEditor.Count

		    System.Boolean boolean16 = assetInEditor.TryGetComponent<ProjectM.VBloodUnitTagComponent>(local5) //(T& component)

		    if (boolean16 != False)
                goto INSN_1818151A0
            endif
		    ulong local97 = 0

		    [instruction error - managed method being called is null]

		    INSN_1818151A0:
		      = local5.

		    [instruction error - managed method being called is null]

		    System.Int32 int322 = .Add()

		    if (count == 0)
                goto INSN_181815225
            endif

		    System.Boolean boolean17 = .AddComponentData<ProjectM.VBloodUnitSpawnSource>(entity, local5) //(Entity entity, T componentData)

		    INSN_181815225:

		    Unity.Entities.DynamicBuffer`1<ProjectM.UnitCompositionGroupEntry> dynamicBuffer4 = .AddBuffer<ProjectM.UnitCompositionGroupEntry>()

		    System.Int32 length2 = .Length
		    ulong local106 = 0
		      = local5.

		    System.Boolean boolean18 = UnityEngine.Object.op_Inequality()

		    if (boolean18 == False)
                goto INSN_1818152DB
            endif
		      = local5.
		      = length.

		    INSN_1818152DB:
		    ulong local110 = 0
		    ulong local112 = 0

		    System.Boolean boolean19 = UnityEngine.Object.op_Inequality(local110, local112) //(Object x, Object y)

		    if (boolean19 == False)
                goto INSN_181815327
            endif

		    [instruction error - managed method being called is null]

		    INSN_181815327:

		    System.Int32 int323 = .Add()

		    System.Boolean boolean20 = assetInEditor.TryGetComponent<ProjectM.UnitRespawnTimeAuthoring>(local5) //(T& component)

		    if (boolean20 == False)
                goto INSN_18181556D
            endif
		      = local5.
		      = local5.
		      = local5.

		    INSN_1818153AA:
		      = local5.

		    System.Boolean boolean21 = UnityEngine.Object.op_Inequality()

		    if (boolean21 == False)
                goto INSN_181815406
            endif
		      = local5.
		      = boolean21.

		    INSN_181815406:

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
                goto INSN_181815505
            endif

		    T item = .Item

		    if (constant271 == 0)
                goto INSN_181815500
            endif

		    list.Add(local129) //(T item)

		    INSN_181815500:
		    local129 += 1

		    INSN_181815505:
		    System.Int32 _size = list._size

		    if (_size <= 0)
                goto INSN_181815568
            endif

		    if (_size != 0)
                goto INSN_18181551F
            endif
		    ulong local133 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    INSN_18181551F:
		    T[] _items = list._items
		    T local135 = _items[0]

		    T item2 = .Item
		      = .

		    System.Boolean boolean22 = .AddComponentData<ProjectM.VBloodUnitSpawnSource>()

		    INSN_181815568:

		    INSN_18181556D:
		    ulong local140 = 0
		      = local5.

		    System.Boolean boolean23 = UnityEngine.Object.op_Inequality()

		    if (boolean23 == False)
                goto INSN_181815619
            endif
		      = local5.

		    ProjectM.PrefabGUID prefabGuid = local124.PrefabGuid

		    INSN_181815619:
		    ulong local147 = 0
		    ulong local151 = 0

		    System.Boolean boolean24 = .AddComponentData<ProjectM.UnitCompositionSpawner>()

		    Unity.Entities.DynamicBuffer`1<ProjectM.UnitCompositionActiveUnit> dynamicBuffer5 = .AddBuffer<ProjectM.UnitCompositionActiveUnit>()

		    if ( > 0)
                goto INSN_181815788
            endif
		    ulong local157 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    INSN_181815788:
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
                goto INSN_181815914
            endif
		    local33 += local33

		    INSN_181815914:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.GlobalPatrolsAuthoring
	System.Void .ctor()

		base..ctor()
		return


