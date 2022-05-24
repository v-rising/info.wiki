Type: StripComponentInWorldSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripComponentInWorldSystem
	System.Void OnCreate()
		System.Collections.Generic.List`1<Unity.Entities.ComponentType> list = new System.Collections.Generic.List`1<Unity.Entities.ComponentType>()

		list..ctor()
		this._ComponentReuse = list
		System.Collections.Generic.Dictionary`2<Unity.Entities.EntityArchetype,Unity.Entities.EntityArchetype> dictionary = new System.Collections.Generic.Dictionary`2<Unity.Entities.EntityArchetype,Unity.Entities.EntityArchetype>()

		dictionary..ctor()
		this._ArchetypeMapping = dictionary
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ChunkComponent<Unity.Rendering.HybridChunkInfo>()
		local4[0] = componentType
		System.Int32 3 = 3

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(3, local4) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_1836B4082
            endif
		endif
        
		local3[0] = entityQueryDesc

		[instruction error - managed method being called is null]
		this._HybridChunkInfoQuery = constant59
		Unity.Entities.EntityQueryDesc[] local9 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local10 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ChunkComponent<Unity.Rendering.ChunkWorldRenderBounds>()
		local10[0] = componentType2
		System.Int32 3 = 3

		Unity.Entities.EntityQueryDesc entityQueryDesc2 = SystemUtilities.CreateEntityQueryDesc(3, local10) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc2 == 0)
            goto INSN_1836B3BB6
        endif

		if (entityQueryDesc2 == 0)
            goto INSN_1836B40B2
        endif

		INSN_1836B3BB6:
		local9[0] = entityQueryDesc2

		[instruction error - managed method being called is null]
		this._ChunkWorldRenderBoundsQuery = constant75
		Unity.Entities.EntityQueryDesc[] local15 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local16 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'DestroyArchetype' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local16[0] = componentType3
		System.Int32 3 = 3

		Unity.Entities.EntityQueryDesc entityQueryDesc3 = SystemUtilities.CreateEntityQueryDesc(3, local16) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc3 == 0)
            goto INSN_1836B3C99
        endif

		if (entityQueryDesc3 == 0)
            goto INSN_1836B40E2
        endif

		INSN_1836B3C99:
		local15[0] = entityQueryDesc3

		[instruction error - managed method being called is null]
		this._ArchetypesToDestroyQuery = constant95

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Static' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Int32 typeIndex = Unity.Entities.TypeManager.GetTypeIndex(typeFromHandle2) //(Type type)
		this._StaticComponentTypeIndex = typeIndex
		System.Collections.Generic.HashSet`1<System.Int32> hashSet = new System.Collections.Generic.HashSet`1<System.Int32>()

		hashSet..ctor()

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'Static' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Int32 typeIndex2 = Unity.Entities.TypeManager.GetTypeIndex(typeFromHandle3) //(Type type)

		System.Boolean boolean = hashSet.Add(typeIndex2) //(T item)

		System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'SpawnTag' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Int32 typeIndex3 = Unity.Entities.TypeManager.GetTypeIndex(typeFromHandle4) //(Type type)

		System.Boolean boolean2 = hashSet.Add(typeIndex3) //(T item)

		System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'ParentTerrain' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Int32 typeIndex4 = Unity.Entities.TypeManager.GetTypeIndex(typeFromHandle5) //(Type type)

		System.Boolean boolean3 = hashSet.Add(typeIndex4) //(T item)

		System.Type typeFromHandle6 = System.Type.GetTypeFromHandle({'PlacementDestroyData' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Int32 typeIndex5 = Unity.Entities.TypeManager.GetTypeIndex(typeFromHandle6) //(Type type)

		System.Boolean boolean4 = hashSet.Add(typeIndex5) //(T item)

		System.Type typeFromHandle7 = System.Type.GetTypeFromHandle({'TileData' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Int32 typeIndex6 = Unity.Entities.TypeManager.GetTypeIndex(typeFromHandle7) //(Type type)

		System.Boolean boolean5 = hashSet.Add(typeIndex6) //(T item)

		System.Type typeFromHandle8 = System.Type.GetTypeFromHandle({'PrefabGUID' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Int32 typeIndex7 = Unity.Entities.TypeManager.GetTypeIndex(typeFromHandle8) //(Type type)

		System.Boolean boolean6 = hashSet.Add(typeIndex7) //(T item)

		System.Type typeFromHandle9 = System.Type.GetTypeFromHandle({'TerrainChunk' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Int32 typeIndex8 = Unity.Entities.TypeManager.GetTypeIndex(typeFromHandle9) //(Type type)

		System.Boolean boolean7 = hashSet.Add(typeIndex8) //(T item)

		System.Type typeFromHandle10 = System.Type.GetTypeFromHandle({'TilePosition' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Int32 typeIndex9 = Unity.Entities.TypeManager.GetTypeIndex(typeFromHandle10) //(Type type)

		System.Boolean boolean8 = hashSet.Add(typeIndex9) //(T item)

		System.Type typeFromHandle11 = System.Type.GetTypeFromHandle({'LocalToWorld' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Int32 typeIndex10 = Unity.Entities.TypeManager.GetTypeIndex(typeFromHandle11) //(Type type)

		System.Boolean boolean9 = hashSet.Add(typeIndex10) //(T item)

		System.Type typeFromHandle12 = System.Type.GetTypeFromHandle({'CastleBuildingAttachToParentsBuffer' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Int32 typeIndex11 = Unity.Entities.TypeManager.GetTypeIndex(typeFromHandle12) //(Type type)

		System.Boolean boolean10 = hashSet.Add(typeIndex11) //(T item)

		System.Type typeFromHandle13 = System.Type.GetTypeFromHandle({'CastleBuildingAttachedChildrenBuffer' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Int32 typeIndex12 = Unity.Entities.TypeManager.GetTypeIndex(typeFromHandle13) //(Type type)

		System.Boolean boolean11 = hashSet.Add(typeIndex12) //(T item)

		System.Type typeFromHandle14 = System.Type.GetTypeFromHandle({'ChildPrefabTag' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Int32 typeIndex13 = Unity.Entities.TypeManager.GetTypeIndex(typeFromHandle14) //(Type type)

		System.Boolean boolean12 = hashSet.Add(typeIndex13) //(T item)

		System.Type typeFromHandle15 = System.Type.GetTypeFromHandle({'TileModel' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Int32 typeIndex14 = Unity.Entities.TypeManager.GetTypeIndex(typeFromHandle15) //(Type type)

		System.Boolean boolean13 = hashSet.Add(typeIndex14) //(T item)

		System.Type typeFromHandle16 = System.Type.GetTypeFromHandle({'RunCastleCleanupOnDeath' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Int32 typeIndex15 = Unity.Entities.TypeManager.GetTypeIndex(typeFromHandle16) //(Type type)

		System.Boolean boolean14 = hashSet.Add(typeIndex15) //(T item)

		System.Type typeFromHandle17 = System.Type.GetTypeFromHandle({'TileModelLayer' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Int32 typeIndex16 = Unity.Entities.TypeManager.GetTypeIndex(typeFromHandle17) //(Type type)

		System.Boolean boolean15 = hashSet.Add(typeIndex16) //(T item)

		System.Type typeFromHandle18 = System.Type.GetTypeFromHandle({'TerrainChunkShared' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Int32 typeIndex17 = Unity.Entities.TypeManager.GetTypeIndex(typeFromHandle18) //(Type type)

		System.Boolean boolean16 = hashSet.Add(typeIndex17) //(T item)

		System.Type typeFromHandle19 = System.Type.GetTypeFromHandle({'SceneTag' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Int32 typeIndex18 = Unity.Entities.TypeManager.GetTypeIndex(typeFromHandle19) //(Type type)

		System.Boolean boolean17 = hashSet.Add(typeIndex18) //(T item)

		System.Type typeFromHandle20 = System.Type.GetTypeFromHandle({'SceneSection' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Int32 typeIndex19 = Unity.Entities.TypeManager.GetTypeIndex(typeFromHandle20) //(Type type)

		System.Boolean boolean18 = hashSet.Add(typeIndex19) //(T item)

		System.Type typeFromHandle21 = System.Type.GetTypeFromHandle({'EditorRenderData' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Int32 typeIndex20 = Unity.Entities.TypeManager.GetTypeIndex(typeFromHandle21) //(Type type)

		System.Boolean boolean19 = hashSet.Add(typeIndex20) //(T item)
		this._StaticBakedDestroyComponents = hashSet

		base.RequireSingletonForUpdate<ProjectM.LoadToTargetWorld>()
		return
		throw new System.NullReferenceException()

		INSN_1836B4082:

		INSN_1836B40B2:

		INSN_1836B40E2:



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripComponentInWorldSystem
	System.Void OnDestroy()
		  = .

		if (constant6 != 0)

		    .Clear()
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripComponentInWorldSystem
	System.Boolean DestroyBecauseOfStaticBaked(System.Collections.Generic.List`1<Unity.Entities.ComponentType> componentsInArchetype)
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    System.Int32 _StaticComponentTypeIndex = this._StaticComponentTypeIndex

		    if ( == _StaticComponentTypeIndex)
		        local4 += 1
		    else
		        local4 += 1
		    endif
            

		    .Dispose()

		    if (constant18 != 0)
                goto INSN_1836B22F9
            endif

		    if (local4 == 0)
                goto INSN_1836B2205
            endif
		    System.Int32 -1 = 4294967295

		    INSN_1836B2205:

		    if (local5 == 0)
                goto INSN_1836B22E2
            endif

		    System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 == False)
                goto INSN_1836B229E
            endif

		    System.Boolean boolean3 = .Contains(local3) //(T item)

		    if (boolean3 != False)
                goto INSN_1836B2250
            endif
		    ulong local18 = 0

		    INSN_1836B229E:

		    .Dispose()

		    if (constant37 != 0)
                goto INSN_1836B230A
            endif
		    return local18

		    INSN_1836B22E2:
		    ulong local21 = 0
		    return local21
		    throw new System.NullReferenceException()

		    INSN_1836B22F9:
		    throw new System.NullReferenceException()

		    INSN_1836B230A:



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripComponentInWorldSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0

		ProjectM.LoadToTargetWorld singleton = .GetSingleton<ProjectM.LoadToTargetWorld>()
		ProjectM.WorldType local6 = singleton.WorldType

		System.Collections.Generic.HashSet`1<System.Int32> componentsToStrip = ProjectM.Shared.Systems.StripComponentInWorldSystem.GetComponentsToStrip(local6) //(WorldType worldType)

		if ( != local3)

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<Unity.Entities.ArchetypeChunk> allChunks = .GetAllChunks()

		    if (local3 < )
		        System.Collections.Generic.Dictionary`2<Unity.Entities.EntityArchetype,Unity.Entities.EntityArchetype> _ArchetypeMapping = this._ArchetypeMapping

		        [instruction error - managed method being called is null]
		        throw new System.NullReferenceException()

		        if (local16 == 0)
		            System.Collections.Generic.List`1<Unity.Entities.ComponentType> _ComponentReuse = this._ComponentReuse

		            _ComponentReuse.Clear()

		            [instruction error - managed method being called is null]
		            System.Int32 2 = 2

		            Unity.Collections.NativeArray`1<Unity.Entities.ComponentType> componentTypes = .GetComponentTypes()

		            while (local3 < constant40)

		                System.Boolean boolean = componentsToStrip.Contains(local3) //(T item)

		                if (boolean == False)
		                    System.Collections.Generic.List`1<Unity.Entities.ComponentType> _ComponentReuse2 = this._ComponentReuse

		                    _ComponentReuse2.Add(local3) //(T item)
		                endif
                        
		                local3 += 1
		            endwhile
                    
		            System.Collections.Generic.List`1<Unity.Entities.ComponentType> _ComponentReuse3 = this._ComponentReuse

		            System.Boolean boolean2 = this.DestroyBecauseOfStaticBaked(_ComponentReuse3) //(List`1 componentsInArchetype)
		            System.Collections.Generic.List`1<Unity.Entities.ComponentType> _ComponentReuse4 = this._ComponentReuse

		            if (1 != 0)
                        goto INSN_1836B44B8
                    endif
		            System.Collections.Generic.Dictionary`2<Unity.Entities.EntityArchetype,Unity.Entities.EntityArchetype> _ArchetypeMapping2 = this._ArchetypeMapping

		            [instruction error - managed method being called is null]
		            ulong local30 = 0
		            throw new System.NullReferenceException()
		        endif
                
		        local3 += 1

		        INSN_1836B44B8:

		        if (local16 == 0)
                    goto INSN_1836B454D
                endif

		        .Clear()
		        System.Collections.Generic.List`1<Unity.Entities.ComponentType> _ComponentReuse5 = this._ComponentReuse

		        System.Type typeFromHandle = System.Type.GetTypeFromHandle({'DestroyArchetype' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		        ulong local37 = 0

		        ..ctor(typeFromHandle, local37) //(Type type, AccessMode accessModeType)

		        _ComponentReuse5.Add()

		        INSN_1836B454D:

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager
		        System.Collections.Generic.List`1<Unity.Entities.ComponentType> _ComponentReuse6 = this._ComponentReuse

		        Unity.Entities.ComponentType[] componentTypeArray = _ComponentReuse6.ToArray()

		        Unity.Entities.EntityArchetype entityArchetype = .CreateArchetype(componentTypeArray) //(ComponentType[] types)
		        System.Collections.Generic.Dictionary`2<Unity.Entities.EntityArchetype,Unity.Entities.EntityArchetype> _ArchetypeMapping3 = this._ArchetypeMapping

		        [instruction error - managed method being called is null]
		        throw new System.NullReferenceException()
		        local3 += 1
		    endif
            

		    Unity.Entities.EntityTypeHandle entityTypeHandle = base.GetEntityTypeHandle()
		    System.Int32 local49 = entityTypeHandle.m_Length

		    System.Int32 int32 = Unity.Entities.ArchetypeChunkArray.CalculateEntityCount()
		    Unity.Entities.Entity[] local52 = new Unity.Entities.Entity[int32]
		    Unity.Entities.EntityArchetype[] local53 = new Unity.Entities.EntityArchetype[int32]
		    ulong local54 = 0

		    while (local54 < )

		        Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()
		        System.Collections.Generic.Dictionary`2<Unity.Entities.EntityArchetype,Unity.Entities.EntityArchetype> _ArchetypeMapping4 = this._ArchetypeMapping

		        [instruction error - managed method being called is null]

		        Unity.Entities.EntityArchetype item = _ArchetypeMapping4.Item
		        ulong local61 = 0

		        if (local61 < constant79)
		            local54 += 1
		            local52[0] = local61
		            local53[0] = item
		            local61 += 1
		        endif
                
		        local54 += 1
		    endwhile
            
		    ulong local62 = 0
		    System.Int32 length = local52.Length
		    Unity.Entities.EntityArchetype local64 = local53[local57]
		    ulong local65 = 0

		    System.Boolean boolean3 = local64.Equals(local65) //(Object obj)

		    if (boolean3 != False)
                goto INSN_1836B46FA
            endif

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager
		    Unity.Entities.EntityArchetype local71 = local53[local57]
		    Unity.Entities.Entity local72 = local52[local57]

		    .SetArchetype(local72, local71) //(Entity entity, EntityArchetype archetype)
		    local62 += 1

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager
		    Unity.Entities.EntityQuery _HybridChunkInfoQuery = this._HybridChunkInfoQuery

		    .RemoveChunkComponentData<Unity.Rendering.HybridChunkInfo>(_HybridChunkInfoQuery) //(EntityQuery entityQuery)

		    Unity.Entities.EntityManager entityManager5 = base.EntityManager
		    Unity.Entities.EntityQuery _ChunkWorldRenderBoundsQuery = this._ChunkWorldRenderBoundsQuery

		    .RemoveChunkComponentData<Unity.Rendering.ChunkWorldRenderBounds>(_ChunkWorldRenderBoundsQuery) //(EntityQuery entityQuery)

		    Unity.Entities.EntityManager entityManager6 = base.EntityManager
		    Unity.Entities.EntityQuery _HybridChunkInfoQuery2 = this._HybridChunkInfoQuery

		    .RemoveChunkComponentData<Unity.Rendering.ChunkWorldRenderBounds>(_HybridChunkInfoQuery2) //(EntityQuery entityQuery)

		    Unity.Entities.EntityManager entityManager7 = base.EntityManager
		    Unity.Entities.EntityQuery _ChunkWorldRenderBoundsQuery2 = this._ChunkWorldRenderBoundsQuery

		    .RemoveChunkComponentData<Unity.Rendering.ChunkWorldRenderBounds>(_ChunkWorldRenderBoundsQuery2) //(EntityQuery entityQuery)

		    System.Int32 int322 = .CalculateEntityCount()

		    Unity.Entities.EntityManager entityManager8 = base.EntityManager
		    Unity.Entities.EntityQuery _ArchetypesToDestroyQuery = this._ArchetypesToDestroyQuery

		    .DestroyEntity(_ArchetypesToDestroyQuery) //(EntityQuery entityQuery)
		    throw new System.MissingMethodException()

		    if (local91 != 0)
                goto INSN_1836B497E
            endif
		endif
        
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1836B497E:



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripComponentInWorldSystem
	static System.Collections.Generic.HashSet`1<System.Int32> GetComponentsToStrip(ProjectM.WorldType worldType)
		System.Int32 local1 = worldType.value__
		System.Int32 80 = 80
		System.Collections.Generic.Dictionary`2<ProjectM.WorldType,System.Collections.Generic.HashSet`1<System.Int32>> dictionary = new System.Collections.Generic.Dictionary`2<ProjectM.WorldType,System.Collections.Generic.HashSet`1<System.Int32>>()

		dictionary..ctor()
		. = dictionary
		  = .
		throw new System.NullReferenceException()

		if (local4 == 0)
		    System.Collections.Generic.HashSet`1<System.Int32> hashSet = new System.Collections.Generic.HashSet`1<System.Int32>()

		    hashSet..ctor()

		    if (local1 != 2)

		        if (local1 == 4)
		        endif
                

		        ProjectM.Shared.Systems.StripComponentInWorldSystem.AddComponentTypesWithAttribute()
		    endif
            

		    if (local1 != 2)
                goto INSN_1836B3410
            endif
		    ulong local7 = 0

		    Unity.Entities.TypeManager/TypeInfo[] allTypes = Unity.Entities.TypeManager.GetAllTypes()
		    ulong local9 = 0
		    System.Int32 length = allTypes.Length

		    if (local9 >= length)
                goto INSN_1836B3373
            endif
		    System.Int32 0 = 0
		     += 0
		    Unity.Entities.TypeManager/TypeInfo typeInfo = allTypes[]

		    System.Type type = .Type
		    ulong local15 = 0

		    System.Boolean boolean = type.Equals(local15) //(Object obj)

		    if (boolean != False)
                goto INSN_1836B336A
            endif

		    System.Type type2 = .Type

		    System.String fullName = type2.FullName

		    System.Boolean boolean2 = fullName.StartsWith("Unity.Rendering") //(String value)

		    if (boolean2 == False)
                goto INSN_1836B336A
            endif

		    System.Type type3 = .Type

		    System.Int32 typeIndex = Unity.Entities.TypeManager.GetTypeIndex(type3) //(Type type)

		    System.Boolean boolean3 = hashSet.Add(typeIndex) //(T item)

		    INSN_1836B336A:
		    local9 += 1

		    INSN_1836B3373:

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'HybridChunkInfo' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Int32 typeIndex2 = Unity.Entities.TypeManager.GetTypeIndex(typeFromHandle) //(Type type)

		    System.Boolean boolean4 = hashSet.Add(typeIndex2) //(T item)

		    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'ChunkWorldRenderBounds' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Int32 typeIndex3 = Unity.Entities.TypeManager.GetTypeIndex(typeFromHandle2) //(Type type)

		    System.Boolean boolean5 = hashSet.Add(typeIndex3) //(T item)

		    INSN_1836B3410:

		    System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'BuiltinMaterialPropertyUnity_SHAr' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Int32 typeIndex4 = Unity.Entities.TypeManager.GetTypeIndex(typeFromHandle3) //(Type type)

		    System.Boolean boolean6 = hashSet.Add(typeIndex4) //(T item)

		    System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'BuiltinMaterialPropertyUnity_SHAg' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Int32 typeIndex5 = Unity.Entities.TypeManager.GetTypeIndex(typeFromHandle4) //(Type type)

		    System.Boolean boolean7 = hashSet.Add(typeIndex5) //(T item)

		    System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'BuiltinMaterialPropertyUnity_SHAb' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Int32 typeIndex6 = Unity.Entities.TypeManager.GetTypeIndex(typeFromHandle5) //(Type type)

		    System.Boolean boolean8 = hashSet.Add(typeIndex6) //(T item)

		    System.Type typeFromHandle6 = System.Type.GetTypeFromHandle({'BuiltinMaterialPropertyUnity_SHBr' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Int32 typeIndex7 = Unity.Entities.TypeManager.GetTypeIndex(typeFromHandle6) //(Type type)

		    System.Boolean boolean9 = hashSet.Add(typeIndex7) //(T item)

		    System.Type typeFromHandle7 = System.Type.GetTypeFromHandle({'BuiltinMaterialPropertyUnity_SHBg' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Int32 typeIndex8 = Unity.Entities.TypeManager.GetTypeIndex(typeFromHandle7) //(Type type)

		    System.Boolean boolean10 = hashSet.Add(typeIndex8) //(T item)

		    System.Type typeFromHandle8 = System.Type.GetTypeFromHandle({'BuiltinMaterialPropertyUnity_SHBb' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Int32 typeIndex9 = Unity.Entities.TypeManager.GetTypeIndex(typeFromHandle8) //(Type type)

		    System.Boolean boolean11 = hashSet.Add(typeIndex9) //(T item)

		    System.Type typeFromHandle9 = System.Type.GetTypeFromHandle({'BuiltinMaterialPropertyUnity_SHC' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Int32 typeIndex10 = Unity.Entities.TypeManager.GetTypeIndex(typeFromHandle9) //(Type type)

		    System.Boolean boolean12 = hashSet.Add(typeIndex10) //(T item)

		    System.Type typeFromHandle10 = System.Type.GetTypeFromHandle({'BlendProbeTag' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Int32 typeIndex11 = Unity.Entities.TypeManager.GetTypeIndex(typeFromHandle10) //(Type type)

		    System.Boolean boolean13 = hashSet.Add(typeIndex11) //(T item)

		    System.Type typeFromHandle11 = System.Type.GetTypeFromHandle({'AmbientProbeTag' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Int32 typeIndex12 = Unity.Entities.TypeManager.GetTypeIndex(typeFromHandle11) //(Type type)

		    System.Boolean boolean14 = hashSet.Add(typeIndex12) //(T item)

		    System.Int32 typeIndex13 = Unity.Entities.TypeManager.GetTypeIndex()

		    System.Boolean boolean15 = hashSet.Add(typeIndex13) //(T item)
		      = .
		    typeIndex13 = local1
		    throw new System.NullReferenceException()
		endif
        
		  = .

		System.Collections.Generic.HashSet`1<System.Int32> item = .Item
		return item
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripComponentInWorldSystem
	static System.Void AddComponentTypesWithAttribute(System.Collections.Generic.HashSet`1<System.Int32> componentsToStrip, ProjectM.WorldType worldType)
		System.Int32 local2 = worldType.value__
		System.Int32 80 = 80
		ulong local4 = 0

		Unity.Entities.TypeManager/TypeInfo[] allTypes = Unity.Entities.TypeManager.GetAllTypes()
		ulong local6 = 0
		ulong local7 = 0
		System.Int32 True = 1
		System.Int32 length = allTypes.Length

		if (local6 < length)
		    System.Int32 0 = 0
		     += 0
		    Unity.Entities.TypeManager/TypeInfo typeInfo = allTypes[]

		    System.Type type = .Type
		    ulong local13 = 0

		    System.Boolean boolean = type.Equals(local13) //(Object obj)

		    if (boolean == False)

		        System.Type type2 = .Type

		        System.Type typeFromHandle = System.Type.GetTypeFromHandle({'ComponentInWorldAttribute' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        System.Object[] customAttributes = type2.GetCustomAttributes(typeFromHandle, True) //(Type attributeType, Boolean inherit)
		        System.Int32 length2 = customAttributes.Length

		        if (length2 != 0)
		            ulong local22 = 0

		            while (local22 < length2)
		                System.Object object = customAttributes[local22]
		                local22 += 1
		            endwhile
                    

		            if (True != 0)
                        goto INSN_1836B2031
                    endif

		            System.Type type3 = .Type

		            System.Int32 typeIndex = Unity.Entities.TypeManager.GetTypeIndex(type3) //(Type type)

		            System.Boolean boolean2 = componentsToStrip.Add(typeIndex) //(T item)
		        endif
                
		        local7 += 1
		    endif
            
		    return
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripComponentInWorldSystem
	static System.Void DumpArchetypeInformation(Unity.Entities.EntityManager entityManager, System.String description, System.Int32 numToPrint, System.Boolean fullInfo)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 88 = 88
		System.Int32 2 = 2

		..ctor(2) //(Allocator allocator)

		.GetAllArchetypes(local4) //(NativeList`1 allArchetypes)
		System.Collections.Generic.Dictionary`2<Unity.Entities.ComponentType,System.Collections.Generic.List`1<System.Collections.Generic.List`1<ProjectM.Shared.Systems.StripComponentInWorldSystem/TypeWithInfo>>> dictionary = new System.Collections.Generic.Dictionary`2<Unity.Entities.ComponentType,System.Collections.Generic.List`1<System.Collections.Generic.List`1<ProjectM.Shared.Systems.StripComponentInWorldSystem/TypeWithInfo>>>()

		dictionary..ctor()
		System.Collections.Generic.List`1<ProjectM.Shared.Systems.StripComponentInWorldSystem/ArchetypeInfo> list = new System.Collections.Generic.List`1<ProjectM.Shared.Systems.StripComponentInWorldSystem/ArchetypeInfo>()

		list..ctor()

		System.Int32 length = .Length

		if (length > 0)

		    Unity.Entities.EntityArchetype item = .Item

		    [instruction error - managed method being called is null]

		    if (item != 0)
		        System.Int32 2 = 2

		        Unity.Collections.NativeArray`1<Unity.Entities.ComponentType> componentTypes = .GetComponentTypes()
		        System.Collections.Generic.List`1<ProjectM.Shared.Systems.StripComponentInWorldSystem/TypeWithInfo> list2 = new System.Collections.Generic.List`1<ProjectM.Shared.Systems.StripComponentInWorldSystem/TypeWithInfo>()

		        list2..ctor()

		        if ( > 0)

		            Unity.Entities.TypeManager/TypeInfo typeInfo = Unity.Entities.TypeManager.GetTypeInfo()
		            System.Int32 bufferCapacity = typeInfo.BufferCapacity
		            System.UInt64 stableTypeHash = typeInfo.StableTypeHash
		            System.Int32 _HasBlobAssetRefs = typeInfo._HasBlobAssetRefs
		            System.Int32 writeGroupStartIndex = typeInfo.WriteGroupStartIndex

		            list2.Add()
		            throw new System.NullReferenceException()

		            if (local29 == 0)
		                System.Collections.Generic.List`1<System.Collections.Generic.List`1<ProjectM.Shared.Systems.StripComponentInWorldSystem/TypeWithInfo>> list3 = new System.Collections.Generic.List`1<System.Collections.Generic.List`1<ProjectM.Shared.Systems.StripComponentInWorldSystem/TypeWithInfo>>()

		                list3..ctor()
		                throw new System.NullReferenceException()
		            endif
                    

		            System.Collections.Generic.List`1<System.Collections.Generic.List`1<ProjectM.Shared.Systems.StripComponentInWorldSystem/TypeWithInfo>> item2 = dictionary.Item

		            item2.Add(list2) //(T item)
		            local5 += 1
		        endif
                

		        list.Add()
		    endif
            
		    local5 += 1

		    System.Int32 length2 = .Length
		endif
        
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()
		System.Int32 _size = list._size

		System.String string = System.String.Format(" - Count: {0}", _size) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine(string) //(String value)
		System.Func`2<ProjectM.Shared.Systems.StripComponentInWorldSystem/ArchetypeInfo,System.Int32> <>9__17_0 = ProjectM.Shared.Systems.StripComponentInWorldSystem/<>c.<>9__17_0

		if (<>9__17_0 != 0)
            goto INSN_1836B29FC
        endif
		ProjectM.Shared.Systems.StripComponentInWorldSystem/<>c <>c = ProjectM.Shared.Systems.StripComponentInWorldSystem/<>c.<>9
		System.Func`2<ProjectM.Shared.Systems.StripComponentInWorldSystem/ArchetypeInfo,System.Int32> func = new System.Func`2<ProjectM.Shared.Systems.StripComponentInWorldSystem/ArchetypeInfo,System.Int32>()

		func..ctor(<>c, {'<DumpArchetypeInformation>b__17_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 16
		ProjectM.Shared.Systems.StripComponentInWorldSystem/<>c.<>9 = func

		INSN_1836B29FC:

		System.Linq.IOrderedEnumerable`1<ProjectM.Shared.Systems.StripComponentInWorldSystem/ArchetypeInfo> iOrderedEnumerable = System.Linq.Enumerable.OrderByDescending<ProjectM.Shared.Systems.StripComponentInWorldSystem/ArchetypeInfo, System.Int32>(list, func) //(IEnumerable`1 source, Func`2 keySelector)

		if (iOrderedEnumerable == 0)
            goto INSN_1836B2D6B
        endif

		if (local5 < local48)
		    local5 += local5

		    if (local5 == local48)
                goto INSN_1836B2C8D
            endif
		    local5 += 1
		endif
        
		  = iOrderedEnumerable.
		  = local5.

		System.String string2 = System.String.Format()

		System.Text.StringBuilder stringBuilder3 = stringBuilder.Append(string2) //(String value)
		System.Func`2<ProjectM.Shared.Systems.StripComponentInWorldSystem/TypeWithInfo,System.String> <>9__17_2 = ProjectM.Shared.Systems.StripComponentInWorldSystem/<>c.<>9__17_2

		if (<>9__17_2 != 0)
            goto INSN_1836B2BAC
        endif
		ProjectM.Shared.Systems.StripComponentInWorldSystem/<>c <>c2 = ProjectM.Shared.Systems.StripComponentInWorldSystem/<>c.<>9
		System.Func`2<ProjectM.Shared.Systems.StripComponentInWorldSystem/TypeWithInfo,System.String> func2 = new System.Func`2<ProjectM.Shared.Systems.StripComponentInWorldSystem/TypeWithInfo,System.String>()

		func2..ctor(<>c2, {'<DumpArchetypeInformation>b__17_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 24
		ProjectM.Shared.Systems.StripComponentInWorldSystem/<>c.<>9 = func2

		INSN_1836B2BAC:

		System.Linq.IOrderedEnumerable`1<ProjectM.Shared.Systems.StripComponentInWorldSystem/TypeWithInfo> iOrderedEnumerable2 = System.Linq.Enumerable.OrderByDescending<ProjectM.Shared.Systems.StripComponentInWorldSystem/TypeWithInfo, System.String>(local5, func2) //(IEnumerable`1 source, Func`2 keySelector)

		if (iOrderedEnumerable2 == 0)
            goto INSN_1836B2CA7
        endif

		System.Type managedType = .GetManagedType()

		System.String name = managedType.Name

		System.String string3 = System.String.Concat(" ", name, " |") //(String str0, String str1, String str2)

		System.Text.StringBuilder stringBuilder4 = stringBuilder.Append(string3) //(String value)
		endwhile
    
		goto INSN_1836B2F71
    
		string3 += string3
		stringBuilder4 += constant131

		INSN_1836B2CA7:
		local5 += 1

		if (iOrderedEnumerable2 == 0)
        goto INSN_1836B2D05
    endif

		INSN_1836B2D05:

		if (local5 != 0)
        goto INSN_1836B2F77
    endif

		if (local5 == 0)
        goto INSN_1836B2D2B
    endif
		System.Int32 -1 = 4294967295

		INSN_1836B2D2B:

		System.Text.StringBuilder stringBuilder5 = stringBuilder.AppendLine()
		local5 += 1

		if (constant179 > 0)
		endwhile
    
		goto INSN_1836B2F90
    

		INSN_1836B2D6B:
		ulong local78 = 0

		if (iOrderedEnumerable == 0)
        goto INSN_1836B2DA3
    endif

		INSN_1836B2DA3:

		if (local5 != 0)
        goto INSN_1836B2F96
    endif
		ulong local80 = 0

		System.String tempPath = System.IO.Path.GetTempPath()

		System.String string4 = System.IO.Path.Combine()

		System.String string5 = System.IO.Path.ChangeExtension(string4, ".dump") //(String path, String extension)

		System.Boolean boolean = System.IO.File.Exists(string5) //(String path)

		if (boolean == False)
        goto INSN_1836B2EAE
    endif
		System.Int32 1 = 1

		if (local78 >= 10)
        goto INSN_1836B2EAE
    endif

		System.String string6 = .ToString()

		System.String string7 = System.String.Concat(string4, string6) //(String str0, String str1)

		System.String string8 = System.IO.Path.ChangeExtension(string7, ".dump") //(String path, String extension)

		System.Boolean boolean2 = System.IO.File.Exists(string8) //(String path)

		if (boolean2 != False)
        goto INSN_1836B2E40
    endif

		INSN_1836B2EAE:

		System.String string9 = stringBuilder.ToString()

		System.IO.File.WriteAllText(string8, string9) //(String path, String contents)

		System.String string10 = System.String.Concat("Archetype Information written to: ", string8) //(String str0, String str1)

		UnityEngine.Debug.Log(string10) //(Object message)

		System.String string11 = stringBuilder.ToString()

		UnityEngine.Debug.Log(string11) //(Object message)
		return
		throw new System.NullReferenceException()

		INSN_1836B2F77:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1836B2F90:
		throw new System.NullReferenceException()

		INSN_1836B2F96:



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripComponentInWorldSystem
	static System.String GetDumpFilePath(System.String name)
		ulong local1 = 0

		System.String tempPath = System.IO.Path.GetTempPath()

		System.String string = System.IO.Path.Combine(tempPath, name) //(String path1, String path2)

		System.String string2 = System.IO.Path.ChangeExtension(string, ".dump") //(String path, String extension)

		System.Boolean boolean = System.IO.File.Exists(string2) //(String path)

		if (boolean != False)
		    System.UInt64 local10 = local8 + 1

		    if (local8 < 10)

		        System.String string3 = .ToString()

		        System.String string4 = System.String.Concat(string, string3) //(String str0, String str1)

		        System.String string5 = System.IO.Path.ChangeExtension(string4, ".dump") //(String path, String extension)

		        System.Boolean boolean2 = System.IO.File.Exists(string5) //(String path)

		        if (boolean2 == False)
		        endif
                
		        return string2



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripComponentInWorldSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripComponentInWorldSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.LoadToTargetWorld>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LoadToTargetWorld_2 = constant12
		return
		throw new System.NullReferenceException()


