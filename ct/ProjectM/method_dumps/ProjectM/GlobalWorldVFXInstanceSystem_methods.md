Type: GlobalWorldVFXInstanceSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalWorldVFXInstanceSystem
	System.Void OnCreate()
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.WorldVFXSpawn>()
		local4[0] = componentType
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.WorldVFXSpawnManagerIndex>()
		local6[0] = componentType2
		entityQueryDesc.None = local6

		if (componentType2 != 0)
		    local1[0] = entityQueryDesc

		    [instruction error - managed method being called is null]
		    this._AddedQuery = constant50
		    Unity.Entities.EntityQueryDesc[] local9 = new Unity.Entities.EntityQueryDesc[1]
		    Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		    entityQueryDesc2..ctor()
		    Unity.Entities.ComponentType[] local12 = new Unity.Entities.ComponentType[3]

		    Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.WorldVFXSpawn>()
		    local12[0] = componentType3

		    Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.WorldVFXSpawnManagerIndex>()
		    local12[1] = componentType4

		    Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		    local12[2] = componentType5
		    entityQueryDesc2.All = local12

		    if (componentType5 == 0)
                goto INSN_181F9A27C
            endif
		    local9[0] = entityQueryDesc2

		    [instruction error - managed method being called is null]
		    this._UpdateQuery = constant70
		    Unity.Entities.EntityQueryDesc[] local17 = new Unity.Entities.EntityQueryDesc[1]
		    Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		    entityQueryDesc3..ctor()
		    Unity.Entities.ComponentType[] local20 = new Unity.Entities.ComponentType[1]

		    Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadWrite<ProjectM.WorldVFXSpawnManagerIndex>()
		    local20[0] = componentType6
		    entityQueryDesc3.All = local20
		    Unity.Entities.ComponentType[] local22 = new Unity.Entities.ComponentType[1]

		    Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.WorldVFXSpawn>()
		    local22[0] = componentType7
		    entityQueryDesc3.None = local22

		    if (componentType7 == 0)
                goto INSN_181F9A2BC
            endif
		    local17[0] = entityQueryDesc3

		    [instruction error - managed method being called is null]
		    this._RemovedQuery = constant92
		    Unity.Entities.ComponentType[] local25 = new Unity.Entities.ComponentType[2]

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'LocalUser' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		    local25[0] = componentType8

		    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Controller' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		    local25[1] = componentType9

		    [instruction error - managed method being called is null]
		    System.Int32 1 = 1
		    this._LocalPlayerQuery = constant105

		    System.Int32 int32 = UnityEngine.Random.Range(1, 0x2710) //(Int32 minInclusive, Int32 maxExclusive)
		    this._Random = int32
		    System.Int32 4 = 4

		    int32..ctor(4) //(Allocator allocator)
		    this._SpawnEventQueue = constant105
		    System.Int32 4 = 4

		    int32..ctor(4) //(Allocator allocator)
		    ulong local40 = 0
		    this._BusyManagers = constant105
		    System.Int32 4 = 4

		    int32..ctor(local40, 4) //(Int32 capacity, Allocator allocator)
		    ulong local42 = 0
		    this._ManagerIndexToNumEntitiesHashMap = constant105
		    System.Int32 4 = 4

		    int32..ctor(local42, 4) //(Int32 capacity, Allocator allocator)
		    ulong local43 = 0
		    this._ManagerIndexToVFXListIndex = constant105
		    System.Int32 4 = 4

		    int32..ctor(4) //(Allocator allocator)
		    this._AvailableManagerIndices = constant105

		    .Add()
		    local43 += 1

		    UnityEngine.GameObject gameObject = UnityEngine.GameObject.Find("/WorldVFXManager Parent") //(String name)
		    ulong local47 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(gameObject, local47) //(Object x, Object y)

		    if (boolean != False)
		        UnityEngine.GameObject gameObject2 = new UnityEngine.GameObject()

		        gameObject2..ctor("WorldVFXManager Parent") //(String name)
		    endif
            
		    this._WorldVFXManagerParent = gameObject
		    System.Collections.Generic.List`1<UnityEngine.GameObject> list = new System.Collections.Generic.List`1<UnityEngine.GameObject>()

		    list..ctor()
		    this._OriginalManagerPrefabs = list
		    System.Collections.Generic.List`1<UnityEngine.GameObject> list2 = new System.Collections.Generic.List`1<UnityEngine.GameObject>()

		    list2..ctor()
		    this._WorldVFXManagers = list2
		    System.Collections.Generic.List`1<UnityEngine.VFX.VisualEffect> list3 = new System.Collections.Generic.List`1<UnityEngine.VFX.VisualEffect>()

		    list3..ctor()
		    this._ManagedVFXSystems = list3
		    System.Collections.Generic.List`1<UnityEngine.VFX.VFXEventAttribute> list4 = new System.Collections.Generic.List`1<UnityEngine.VFX.VFXEventAttribute>()

		    list4..ctor()
		    this._ManagerEventAttributes = list4
		    this._MaxSpawnRangeSq = 100
		    return
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalWorldVFXInstanceSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalWorldVFXInstanceSystem
	System.Void OnUpdate()
		System.Int32 104 = 104
		ulong local2 = 0
		ulong local3 = 0

		Unity.Core.TimeData time = base.Time

		this.AddSpawns(local3) //(Single elapsedTime)

		this.RemoveSpawns()

		System.Int32 int32 = .CalculateChunkCount()
		System.Int32 30 = 30

		.UpdateChunkRange(int32, 30, 0.5) //(Int32 chunkCountInQuery, Int32 frameRate, Single updateFrequency)

		.Clear()

		.Clear()

		Unity.Entities.Entity localUser = this.GetLocalUser()
		ulong local11 = 0

		[instruction error - managed method being called is null]

		System.Boolean boolean = Unity.Entities.Entity.op_Equality(localUser, localUser) //(Entity lhs, Entity rhs)

		if (boolean == False)
		    ulong local14 = 0

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>(local14) //(Entity entity)
		      = componentData.

		    Unity.Entities.ComponentTypeHandle`1<ProjectM.WorldVFXSpawnManagerIndex> componentTypeHandle = .GetComponentTypeHandle<ProjectM.WorldVFXSpawnManagerIndex>()

		    Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Translation> componentTypeHandle2 = .GetComponentTypeHandle<Unity.Transforms.Translation>()

		    Unity.Entities.EntityTypeHandle entityTypeHandle = base.GetEntityTypeHandle()
		    Unity.Entities.EntityQuery _UpdateQuery = this._UpdateQuery

		    JobExtensions.RunWithoutJobs<ProjectM.UpdateDynamicWorldVFXSpawnQueueJob>()

		    System.Int32 length = .Length

		    if (length > 0)

		        T item = .Item

		        this.SendSpawnEvent()
		        local2 += 1

		        System.Int32 length2 = .Length
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalWorldVFXInstanceSystem
	System.Void AddSpawns(System.Single elapsedTime)
		ulong local3 = 0

		System.Boolean isEmpty = .IsEmpty

		if (isEmpty == False)
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		    while (local3 < )

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        ProjectM.WorldVFXSpawn componentData = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.WorldVFXSpawn>()
		        UnityEngine.GameObject spawnedVisualEffect = componentData.SpawnedVisualEffect

		        System.Int32 orCreateWorldVFXManagerIndex = this.GetOrCreateWorldVFXManagerIndex(spawnedVisualEffect) //(GameObject vfxPrefab)
		        Unity.Mathematics.Random _Random = this._Random
		        System.UInt32 local19 = _Random.state
		        this._Random = local19

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        System.Boolean boolean = .AddComponentData<ProjectM.WorldVFXSpawnManagerIndex>()
		        local3 += 1
		    endwhile
            
		    throw new System.MissingMethodException()

		    if (local23 != 0)
                goto INSN_181F99468
            endif
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_181F99468:



	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalWorldVFXInstanceSystem
	System.Void RemoveSpawns()
		ulong local2 = 0
		ulong local3 = 0

		System.Boolean isEmpty = .IsEmpty

		if (isEmpty == False)
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		    while (local3 < )

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        ProjectM.WorldVFXSpawnManagerIndex componentData = .GetComponentData<ProjectM.WorldVFXSpawnManagerIndex>()
		        System.Int32 index = componentData.Index

		        System.Boolean boolean = .ContainsKey(index) //(TKey key)

		        if (boolean == False)

		            UnityEngine.Debug.LogWarning("Something went wrong during world VFX manager to entity mapping") //(Object message)
		        else

		            System.Int32 item = .Item
		            System.Int32 local16 = item - 1

		            .set_Item(index, local16) //(TKey key, TValue value)
		        endif
                

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        System.Boolean boolean2 = .RemoveComponent<ProjectM.WorldVFXSpawnManagerIndex>()
		        local3 += 1
		    endwhile
            
		    local3 += 1
		    throw new System.MissingMethodException()

		    if (constant53 != 0)
                goto INSN_181F9AE83
            endif

		    if (local3 == 0)
                goto INSN_181F9AA02
            endif
		    System.Int32 -1 = 4294967295

		    INSN_181F9AA02:

		    ..ctor(3) //(Allocator allocator)

		    Unity.Collections.NativeHashMap`2/Enumerator<TKey,TValue> enumerator = .GetEnumerator()

		    System.Boolean boolean3 = .MoveNext()

		    if (boolean3 == False)
                goto INSN_181F9AACE
            endif

		    Unity.Collections.LowLevel.Unsafe.KeyValue`2<TKey,TValue> current = .Current

		    System.Int32 value = .Value

		    if (value >= 1)
                goto INSN_181F9AA43
            endif

		    System.Int32 key = .Key

		    .Add()

		    INSN_181F9AACE:
		    local24 += 1
		    ulong local33 = 0

		    .Dispose()

		    if (constant82 != 0)
                goto INSN_181F9AE8E
            endif

		    if (local24 == 0)
                goto INSN_181F9AB2C
            endif
		    System.Int32 local34 = local24 - 1

		    INSN_181F9AB2C:

		    System.Int32 length = .Length

		    if (local33 >= length)
                goto INSN_181F9AE64
            endif

		    System.Int32 item2 = .Item

		    System.Int32 item3 = .Item
		    ulong local38 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		      = local33.

		    UnityEngine.Object.Destroy(local33) //(Object obj)

		    local33.RemoveAt(item3) //(Int32 index)

		    local33.RemoveAt(item3) //(Int32 index)

		    local33.RemoveAt(item3) //(Int32 index)

		    local33.RemoveAt(item3) //(Int32 index)

		    local33.Add()

		    System.Boolean boolean4 = local33.Remove(item2) //(TKey key)

		    ..ctor(3) //(Allocator allocator)

		    Unity.Collections.NativeHashMap`2/Enumerator<TKey,TValue> enumerator2 = .GetEnumerator()

		    System.Boolean boolean5 = .MoveNext()

		    if (boolean5 == False)
                goto INSN_181F9AD4A
            endif

		    Unity.Collections.LowLevel.Unsafe.KeyValue`2<TKey,TValue> current2 = .Current

		    System.Int32 value2 = .Value

		    if (value2 <= item3)
                goto INSN_181F9ACC0
            endif

		    System.Int32 key2 = .Key

		    .Add()

		    INSN_181F9AD4A:
		    key2 = local34
		    local34 += 1
		    ulong local50 = 0

		    .Dispose()

		    if (constant131 != 0)
                goto INSN_181F9AE99
            endif

		    if (local34 == 0)
                goto INSN_181F9ADB0
            endif
		    System.Int32 local51 = local34 - 1
		    key2 = local51
		    if ( == 475) local34 = local51

		    INSN_181F9ADB0:

		    System.Int32 length2 = .Length

		    if (length2 <= 0)
                goto INSN_181F9AE34
            endif

		    System.Int32 item4 = .Item

		    System.Int32 item5 = .Item
		    System.Int32 local55 = item5 - 1

		    .set_Item(item4, local55) //(TKey key, TValue value)
		    local50 += 1

		    System.Int32 length3 = .Length

		    INSN_181F9AE34:

		    .Dispose()

		    System.Boolean boolean6 = .Remove(item2) //(TKey key)
		    local33 += 1

		    INSN_181F9AE64:

		    .Dispose()
		endif
        
		return

		INSN_181F9AE83:

		INSN_181F9AE8E:

		INSN_181F9AE99:



	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalWorldVFXInstanceSystem
	System.Int32 GetOrCreateWorldVFXManagerIndex(UnityEngine.GameObject vfxPrefab)
		ProjectM.GlobalWorldVFXInstanceSystem/<>c__DisplayClass29_0 enumeratorInstance = new ProjectM.GlobalWorldVFXInstanceSystem/<>c__DisplayClass29_0()

		enumeratorInstance..ctor()
		enumeratorInstance.vfxPrefab = vfxPrefab
		System.Collections.Generic.List`1<UnityEngine.GameObject> _OriginalManagerPrefabs = this._OriginalManagerPrefabs
		System.Predicate`1<UnityEngine.GameObject> predicate = new System.Predicate`1<UnityEngine.GameObject>()

		predicate..ctor(enumeratorInstance, {'<GetOrCreateWorldVFXManagerIndex>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Int32 int32 = _OriginalManagerPrefabs.FindIndex(predicate) //(Predicate`1 match)

		if (int32 != -1)

		    System.Int32 item = .Item
		    System.Int32 local8 = item + 1

		    .set_Item(int32, local8) //(TKey key, TValue value)
		else
		    UnityEngine.GameObject _WorldVFXManagerParent = this._WorldVFXManagerParent

		    UnityEngine.Transform transform = _WorldVFXManagerParent.transform

		    UnityEngine.GameObject gameObject = UnityEngine.Object.Instantiate<UnityEngine.GameObject>()

		    [instruction error - managed method being called is null]

		    System.String name = gameObject.name

		    System.String string = System.String.Concat("VFXManager_", name) //(String str0, String str1)

		    gameObject.name = string

		    UnityEngine.VFX.VisualEffect component = gameObject.GetComponent<UnityEngine.VFX.VisualEffect>()

		    UnityEngine.VFX.VFXEventAttribute vFXEventAttribute = component.CreateVFXEventAttribute()

		    System.Int32 length = .Length

		    if (length > 0)
		        ulong local23 = 0

		        System.Int32 item2 = .Item
		        int32 = item2

		        if (item2 == -1)
                    goto INSN_181F99926
                endif
		        ulong local25 = 0

		        .RemoveAt(local25) //(Int32 index)
		    else
		    endif
            

		    if (-1 != 0xFFFFFFFFFFFFFFFF)
                goto INSN_181F99981
            endif

		    System.String string2 = System.String.Format("Something has gone wrong with WorldVFXManager mappings in GlobalWorldVFXInstanceSystem, out of available indices. Are number of managers over max ({0})?", local27) //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string2) //(Object message)

		    INSN_181F99981:

		    .Add()
		    System.Collections.Generic.List`1<UnityEngine.GameObject> _OriginalManagerPrefabs2 = this._OriginalManagerPrefabs

		    .Add()
		    System.Collections.Generic.List`1<UnityEngine.GameObject> _OriginalManagerPrefabs3 = this._OriginalManagerPrefabs

		    _OriginalManagerPrefabs3.Add()
		    System.Collections.Generic.List`1<UnityEngine.GameObject> _WorldVFXManagers = this._WorldVFXManagers

		    _WorldVFXManagers.Add(gameObject) //(T item)
		    System.Collections.Generic.List`1<UnityEngine.VFX.VisualEffect> _ManagedVFXSystems = this._ManagedVFXSystems

		    _ManagedVFXSystems.Add(component) //(T item)
		    System.Collections.Generic.List`1<UnityEngine.VFX.VFXEventAttribute> _ManagerEventAttributes = this._ManagerEventAttributes

		    _ManagerEventAttributes.Add(vFXEventAttribute) //(T item)
		endif
        
		return -1
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalWorldVFXInstanceSystem
	System.Int32 GetFirstFreeIndex()

		System.Int32 length = .Length

		if (length > 0)
		    ulong local2 = 0

		    System.Int32 item = .Item

		    if (item != -1)
		        ulong local4 = 0

		        .RemoveAt(local4) //(Int32 index)
		    endif
            
		    return item
		endif
        
		System.Int64 local5 = 0xFFFFFFFF
		return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalWorldVFXInstanceSystem
	System.Void SendSpawnEvent(ProjectM.DynamicWorldVFXSpawnEvent spawnEvent, Unity.Mathematics.float3 playerPos)

		System.Int32 item = .Item
		ulong local4 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.WorldVFXSpawn componentData = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.WorldVFXSpawn>(entityManager, local4) //(EntityManager manager, Entity entity)
		Unity.Mathematics.float3[] vFXSpawnTranslationOffsets = componentData.VFXSpawnTranslationOffsets
		System.Int32 length = vFXSpawnTranslationOffsets.Length
		Unity.Mathematics.Random _Random = this._Random
		System.UInt32 local10 = _Random.state
		this._Random = local10
		Unity.Mathematics.float3[] vFXSpawnTranslationOffsets2 = componentData.VFXSpawnTranslationOffsets
		System.UInt32 local12 = _Random.state
		System.UInt32 local13 = local12 * length
		System.Collections.Generic.List`1<UnityEngine.VFX.VisualEffect> _ManagedVFXSystems = this._ManagedVFXSystems
		local10 = local13
		ulong local15 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = _ManagedVFXSystems._items
		T t = _items[item]
		UnityEngine.VFX.Utility.ExposedProperty _BoundsAttribute = ProjectM.GlobalWorldVFXInstanceSystem._BoundsAttribute

		System.Int32 int32 = UnityEngine.VFX.Utility.ExposedProperty.op_Implicit(_BoundsAttribute) //(ExposedProperty parameter)
		ulong local21 = 0

		[instruction error - managed method being called is null]
		  = int32.

		t.SetVector3(int32, local21) //(Int32 nameID, Vector3 v)
		System.Collections.Generic.List`1<UnityEngine.VFX.VFXEventAttribute> _ManagerEventAttributes = this._ManagerEventAttributes
		ulong local24 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items2 = _ManagerEventAttributes._items
		T t2 = _items2[item]
		UnityEngine.VFX.Utility.ExposedProperty _PositionAttribute = ProjectM.GlobalWorldVFXInstanceSystem._PositionAttribute

		System.Int32 int322 = UnityEngine.VFX.Utility.ExposedProperty.op_Implicit(_PositionAttribute) //(ExposedProperty parameter)
		ulong local30 = 0
		int32 = int322

		[instruction error - managed method being called is null]
		  = int322.

		t2.SetVector3(int32, local30) //(Int32 nameID, Vector3 v)
		System.Collections.Generic.List`1<UnityEngine.VFX.VisualEffect> _ManagedVFXSystems2 = this._ManagedVFXSystems
		ulong local33 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items3 = _ManagedVFXSystems2._items
		T t3 = _items3[item]
		UnityEngine.VFX.Utility.ExposedProperty _SpawnAttribute = ProjectM.GlobalWorldVFXInstanceSystem._SpawnAttribute

		System.Int32 int323 = UnityEngine.VFX.Utility.ExposedProperty.op_Implicit(_SpawnAttribute) //(ExposedProperty parameter)
		System.Collections.Generic.List`1<UnityEngine.VFX.VFXEventAttribute> _ManagerEventAttributes2 = this._ManagerEventAttributes
		int32 = int323
		ulong local40 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items4 = _ManagerEventAttributes2._items
		T t4 = _items4[item]

		t3.SendEvent()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalWorldVFXInstanceSystem
	Unity.Entities.Entity GetLocalUser()
		ulong local2 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()
		throw new System.MissingMethodException()

		if (constant11 == 0)

		    if (local8 == 56)
		        return local7
		    endif
            
		    ulong local10 = 0

		    [instruction error - managed method being called is null]
		    return local9
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalWorldVFXInstanceSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalWorldVFXInstanceSystem
	static System.Void .cctor()

		UnityEngine.VFX.Utility.ExposedProperty exposedProperty = UnityEngine.VFX.Utility.ExposedProperty.op_Implicit("position") //(String name)
		ProjectM.GlobalWorldVFXInstanceSystem._PositionAttribute = exposedProperty

		UnityEngine.VFX.Utility.ExposedProperty exposedProperty2 = UnityEngine.VFX.Utility.ExposedProperty.op_Implicit("Spawn") //(String name)
		 += 8
		ProjectM.GlobalWorldVFXInstanceSystem._PositionAttribute = exposedProperty2

		UnityEngine.VFX.Utility.ExposedProperty exposedProperty3 = UnityEngine.VFX.Utility.ExposedProperty.op_Implicit("BoundsPosition") //(String name)
		 += 16
		ProjectM.GlobalWorldVFXInstanceSystem._PositionAttribute = exposedProperty3



	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalWorldVFXInstanceSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


