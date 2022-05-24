Type: StaticTransformIndexConversion


	Generated Pseudocode:

	Declaring Type: ProjectM.StaticTransformIndexConversion
	System.Void OnUpdate()
		System.Collections.Generic.Dictionary`2<UnityEngine.GameObject,ProjectM.StaticTransformIndexConversion/StaticTransformLookup> networkedIndexLookup = this.NetworkedIndexLookup
		ulong local2 = 0
		ulong local3 = 0

		networkedIndexLookup.Clear()

		Unity.Entities.World world = base.World

		ProjectM.GameObjectLookupConversionSystem existingSystem = world.GetExistingSystem<ProjectM.GameObjectLookupConversionSystem>()
		UnityEngine.GameObject terrain = existingSystem.Terrain
		ulong local8 = 0
		ulong local9 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(terrain, local9) //(Object x, Object y)

		if (boolean == False)
		    UnityEngine.GameObject terrain2 = existingSystem.Terrain

		    System.Boolean boolean2 = ProjectM.Terrain.TerrainAuthoringUtility.TryGetChunkConfig(terrain2, local2, local8) //(GameObject bakedTerrain, ChunkSceneId& chunkId, OrthogonalRotation& rotation)

		    if (boolean2 != False)
		        System.Collections.Generic.List`1<UnityEngine.GameObject> list = new System.Collections.Generic.List`1<UnityEngine.GameObject>()

		        list..ctor()

		        this.FindStaticTransforms(list) //(List`1 staticTransforms)
		        System.Collections.Generic.List`1<ProjectM.StaticTransformIndexConversion/SortableStaticTransform> list2 = new System.Collections.Generic.List`1<ProjectM.StaticTransformIndexConversion/SortableStaticTransform>()

		        list2..ctor()
		        System.Int64 local17 = 32
		        System.Int32 _size = list._size

		        if (local3 < _size)
		            ulong local19 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items = list._items
		             local21 = _items[local17]

		            System.Boolean boolean3 = UnityEngine.Object.op_Equality()

		            if (boolean3 == False)

		                UnityEngine.Transform transform = local21.transform

		                UnityEngine.Vector3 position = local21.position
		                System.Single single = position.z

		                [instruction error - managed method being called is null]
		                  = single.

		                UnityEngine.Transform transform2 = local21.transform

		                UnityEngine.Quaternion rotation = local21.rotation

		                [instruction error - managed method being called is null]

		                UnityEngine.Transform transform3 = local21.transform

		                UnityEngine.Vector3 lossyScale = local21.lossyScale
		                System.Single single2 = lossyScale.z

		                [instruction error - managed method being called is null]
		                  = single2.

		                Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.float4x4.TRS()

		                list2.Add()
		            endif
                    
		            local3 += 1
		            local17 += 8
		        endif
                

		        list2.Sort()
		        UnityEngine.GameObject terrain3 = existingSystem.Terrain

		        Unity.Entities.Entity primaryEntity = base.GetPrimaryEntity(terrain3) //(Object uobject)
		        ulong local49 = 0

		        Unity.Entities.EntityManager dstEntityManager = base.DstEntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.StaticTransformElement> dynamicBuffer = this.AddBuffer<ProjectM.StaticTransformElement>(local49) //(Entity entity)
		        System.Int32 _size2 = list2._size

		        if (local3 >= _size2)
                    goto INSN_180BDAC48
                endif
		        ulong local54 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items2 = list2._items
		        T t = _items2[local3]

		        System.Int32 length = .Length

		        if (length == 0)
                    goto INSN_180BDAB91
                endif

		        System.Int32 length2 = .Length
		        System.Int32 local59 = length2 - 1

		        T item = .Item
		          = .
		          = .
		          = .

		        System.Boolean boolean4 = .Equals()

		        if (boolean4 != False)
                    goto INSN_180BDABC2
                endif

		        INSN_180BDAB91:

		        System.Int32 int32 = .Add()

		        INSN_180BDABC2:

		        System.Int32 length3 = .Length
		        System.Int32 local66 = length3 - 1
		        System.Collections.Generic.Dictionary`2<UnityEngine.GameObject,ProjectM.StaticTransformIndexConversion/StaticTransformLookup> networkedIndexLookup2 = this.NetworkedIndexLookup

		        networkedIndexLookup2.set_Item()
		        local3 += 1
		        local3 += 72
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StaticTransformIndexConversion
	System.Void FindStaticTransforms(System.Collections.Generic.List`1<UnityEngine.GameObject> staticTransforms)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<System.Type> _RequiredTypes = this._RequiredTypes

		_RequiredTypes.Clear()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'IRegisterStaticTransformTypes' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'IRegisterStaticTransformsCustom' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.World world = base.World
		Unity.Entities.World/NoAllocReadOnlyCollection`1<Unity.Entities.ComponentSystemBase> Systems = world.<Systems>k__BackingField

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		System.Type type = local2.GetType()

		System.Boolean isAssignableFrom = typeFromHandle.IsAssignableFrom(type) //(Type c)

		if (isAssignableFrom != False)
		endif
        

		System.Type type2 = local2.GetType()

		System.Boolean isAssignableFrom2 = typeFromHandle2.IsAssignableFrom(type2) //(Type c)

		if (isAssignableFrom2 != False)
		    local3 += 1

		    .Dispose()

		    if (constant52 != 0)
                goto INSN_180BDA508
            endif

		    if (local3 == 0)
                goto INSN_180BDA445
            endif
		    System.Int32 -1 = 4294967295

		    INSN_180BDA445:

		    System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 == False)
                goto INSN_180BDA4AA
            endif

		    .AddConversionEntities()

		    INSN_180BDA4AA:

		    .Dispose()

		    if (constant66 != 0)
                goto INSN_180BDA513
            endif
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_180BDA508:

		    INSN_180BDA513:



	Generated Pseudocode:

	Declaring Type: ProjectM.StaticTransformIndexConversion
	System.Void AddConversionEntities(System.Collections.Generic.List`1<UnityEngine.GameObject> staticTransforms, System.Type componentType)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 2 = 2
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[0]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'PrefabGuidComponent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local5[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(componentType) //(Type type)
		local5[1] = componentType2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		ProjectM.PrefabGuidComponent[] prefabGuidComponentArray = Unity.Entities.EntityQueryExtensionsForComponentArray.ToComponentArray<ProjectM.PrefabGuidComponent>()

		ProjectM.PrefabGuidComponent[] prefabGuidComponentArray2 = System.Linq.Enumerable.ToArray<ProjectM.PrefabGuidComponent>(prefabGuidComponentArray) //(IEnumerable`1 source)

		while (local4 < )
		    ProjectM.PrefabGuidComponent prefabGuidComponent = prefabGuidComponentArray2[local4]

		    UnityEngine.GameObject gameObject = prefabGuidComponent.gameObject

		    staticTransforms.Add(gameObject) //(T item)
		    local4 += 1
		endwhile
        
		throw new System.MissingMethodException()

		if (local22 != 0)
            goto INSN_180BDA102
        endif
		return
		throw new System.IndexOutOfRangeException()

		INSN_180BDA102:



	Generated Pseudocode:

	Declaring Type: ProjectM.StaticTransformIndexConversion
	System.Void RegisterTransformLookupType()
		System.Collections.Generic.List`1<System.Type> _RequiredTypes = this._RequiredTypes

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Type' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Boolean boolean = _RequiredTypes.Contains(typeFromHandle) //(T item)

		if (boolean == False)
		    System.Collections.Generic.List`1<System.Type> _RequiredTypes2 = this._RequiredTypes

		    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Type' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    _RequiredTypes2.Add(typeFromHandle2) //(T item)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StaticTransformIndexConversion
	System.Boolean TryGetStaticTransformIndex(UnityEngine.GameObject gameObject, ProjectM.StaticTransformIndex& transformIndex)
		System.Collections.Generic.Dictionary`2<UnityEngine.GameObject,ProjectM.StaticTransformIndexConversion/StaticTransformLookup> networkedIndexLookup = this.NetworkedIndexLookup
		ulong local4 = 0

		System.Boolean boolean = networkedIndexLookup.TryGetValue(gameObject, local4) //(TKey key, TValue& value)

		if (boolean == False)
		    ulong local6 = 0
		    transformIndex.ChunkSceneId = local6
		    transformIndex. = local6
		    return local6
		endif
        
		transformIndex. = 0
		transformIndex.TransformIndex = local4
		return True
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StaticTransformIndexConversion
	System.Void .ctor()
		System.Collections.Generic.List`1<System.Type> list = new System.Collections.Generic.List`1<System.Type>()

		list..ctor()
		this._RequiredTypes = list
		System.Collections.Generic.Dictionary`2<UnityEngine.GameObject,ProjectM.StaticTransformIndexConversion/StaticTransformLookup> dictionary = new System.Collections.Generic.Dictionary`2<UnityEngine.GameObject,ProjectM.StaticTransformIndexConversion/StaticTransformLookup>()

		dictionary..ctor()
		this.NetworkedIndexLookup = dictionary

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StaticTransformIndexConversion
	System.Void OnCreateForCompiler()

		base..ctor()
		return


