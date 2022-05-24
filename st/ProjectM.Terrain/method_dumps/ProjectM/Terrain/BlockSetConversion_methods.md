Type: BlockSetConversion


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockSetConversion
	System.Void DeclareReferencedPrefabs(System.Collections.Generic.List`1<UnityEngine.GameObject> referencedPrefabs)
		ProjectM.Terrain.BlockSetData rawBlockset = this.RawBlockset
		ulong local3 = 0
		System.Int32 32 = 32
		System.Collections.Generic.List`1<UnityEngine.GameObject> persistantPrefabLookup = rawBlockset.PersistantPrefabLookup

		if (local3 < )
		    System.Collections.Generic.List`1<UnityEngine.GameObject> persistantPrefabLookup2 = rawBlockset.PersistantPrefabLookup
		    ulong local6 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = persistantPrefabLookup2._items
		     local8 = _items[]

		    System.Boolean boolean = UnityEngine.Object.op_Inequality()

		    if (boolean != False)

		        referencedPrefabs.Add()
		    endif
            
		    ProjectM.Terrain.BlockSetData rawBlockset2 = this.RawBlockset
		    local3 += 1
		     += 8
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockSetConversion
	System.Void Convert(Unity.Entities.Entity blockSetEntity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.Terrain.BlockSetData rawBlockset = this.RawBlockset
		System.Collections.Generic.List`1<ProjectM.Terrain.PersistentTileType> persistentTilesByIndex = rawBlockset.PersistentTilesByIndex
		System.Int32 4 = 4

		..ctor(persistentTilesByIndex, 4) //(List`1 persistentTileTypeByIndex, Allocator allocator)
		ProjectM.Terrain.BlockSetData rawBlockset2 = this.RawBlockset
		System.Collections.Generic.List`1<ProjectM.Terrain.PersistentTileType> persistentBaseTilesByIndex = rawBlockset2.PersistentBaseTilesByIndex
		System.Int32 4 = 4

		..ctor(persistentBaseTilesByIndex, 4) //(List`1 persistentTileTypeByIndex, Allocator allocator)
		ProjectM.Terrain.BlockSetData rawBlockset3 = this.RawBlockset

		ProjectM.Terrain.FullBlocksetDefinition fullBlocksetDefinition = ProjectM.Terrain.FullBlocksetDefinition.Create()

		UnityEngine.GameObject gameObject = base.gameObject

		conversionSystem.DeclareLinkedEntityGroup(gameObject) //(GameObject gameObject)
		ProjectM.Terrain.BlocksetAsset blocksetAsset = new ProjectM.Terrain.BlocksetAsset()

		blocksetAsset..ctor()
		ProjectM.Terrain.BlockSetData rawBlockset4 = this.RawBlockset
		blocksetAsset.RawBlockset = rawBlockset4

		Unity.Entities.EntityManagerManagedComponentExtensions.AddComponentData<ProjectM.Terrain.BlocksetAsset>()

		Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.PersistentBlocksetBlockBuffer> dynamicBuffer = .AddBuffer<ProjectM.Terrain.PersistentBlocksetBlockBuffer>(blockSetEntity) //(Entity entity)
		ulong local22 = 0
		ulong local23 = 0
		System.Int32 32 = 32
		ProjectM.Terrain.BlockSetData blockSet = fullBlocksetDefinition.BlockSet
		System.Collections.Generic.List`1<UnityEngine.GameObject> persistantPrefabLookup = blockSet.PersistantPrefabLookup
		System.Int32 _size = persistantPrefabLookup._size

		if (local22 < _size)
		    ulong local27 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = persistantPrefabLookup._items
		     local29 = _items[]

		    System.Boolean boolean = UnityEngine.Object.op_Inequality()

		    if (boolean == False)
		        ulong local33 = 0

		        [instruction error - managed method being called is null]
		    else

		        Unity.Entities.Entity entity = conversionSystem.TryGetPrimaryEntity()
		        ulong local36 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (entity != 0)

		            conversionSystem.DeclareLinkedEntityGroup()
		        endif
                

		        Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.PersistentBlocksetBlockBuffer> buffer = conversionSystem.GetBuffer<ProjectM.Terrain.PersistentBlocksetBlockBuffer>()

		        [instruction error - managed method being called is null]

		        System.Int32 int32 = entity.Add(buffer) //(T elem)
		        local23 += 1
		         += 8
		    endif
            

		    _size.CreateTileSetData()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockSetConversion
	System.Void SetNameRecursive(UnityEngine.Transform current, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem, System.String rootName, System.Int32& counter, System.Boolean makePrefab)
		ulong local8 = 0
		ulong local10 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(current, local10) //(Object x, Object y)

		if (boolean == False)

		    UnityEngine.GameObject gameObject = current.gameObject

		    Unity.Entities.Entity entity = conversionSystem.TryGetPrimaryEntity(gameObject) //(Object uobject)
		    ulong local16 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (entity != 0)

		        if ( != local8)

		            System.Boolean boolean2 = .HasComponent<Unity.Entities.Prefab>(entity) //(Entity entity)

		            if (boolean2 == False)
		                ulong local19 = 0

		                System.Boolean boolean3 = .AddComponentData<Unity.Entities.Prefab>(entity, local19) //(Entity entity, T componentData)
		            endif
                    

		            System.Collections.IEnumerator enumerator = current.GetEnumerator()

		            if (enumerator == 0)
                        goto INSN_18180511A
                    endif

		            if (local8 < local24)
		                local8 += local8
		                local8 += 1
		            endif
                    
		              = local8.
		        endwhile
                
		        goto INSN_18180516B
                
		         += IEnumerator
		        local8 += 328
		        local8 += constant27

		        INSN_18180511A:

		        if (local8 == 0)
                    goto INSN_181805156
                endif

		        INSN_181805156:

		        if (local26 != 0)
                    goto INSN_181805171
                endif
		    endif
            
		    return

		    INSN_18180516B:
		    throw new System.NullReferenceException()

		    INSN_181805171:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockSetConversion
	System.Void CreateTileSetData(Unity.Entities.Entity blockSetEntity, ProjectM.Terrain.FullBlocksetDefinition tileSet, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		. = 18446744073709551614
		ulong local5 = 0
		ulong local6 = 0
		System.UInt16 defaultBlockType = tileSet.DefaultBlockType
		System.UInt32 gridSize = tileSet.GridSize

		System.Boolean boolean = .AddComponentData<ProjectM.Terrain.BlocksetConfig>()

		Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.BlocksetBaseBlocks> dynamicBuffer = .AddBuffer<ProjectM.Terrain.BlocksetBaseBlocks>()
		System.Collections.Generic.Dictionary`2<System.UInt32,ProjectM.Terrain.FullBlocksetDefinition/BaseBlock> baseBlocks = tileSet.BaseBlocks

		System.Collections.Generic.Dictionary`2/ValueCollection<System.UInt32,ProjectM.Terrain.FullBlocksetDefinition/BaseBlock> values = baseBlocks.Values

		System.Collections.Generic.Dictionary`2/ValueCollection/Enumerator<TKey,TValue> enumerator = .GetEnumerator()
		TValue currentValue = enumerator.currentValue

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 != False)

		    System.Boolean hasVariants = .HasVariants

		    if (hasVariants != False)

		        Unity.Entities.Entity entity = .CreateAdditionalEntity(this) //(Component component)

		        System.Boolean boolean3 = .AddComponent<Unity.Entities.Prefab>(entity) //(Entity entity)

		        System.Boolean boolean4 = .AddComponentData<ProjectM.Terrain.ParentTerrain>(entity, local5) //(Entity entity, T componentData)
		        ulong local23 = 0

		        ProjectM.Terrain.TerrainChunk middleOfTheWorld = ProjectM.Terrain.TerrainChunk.MiddleOfTheWorld

		        [instruction error - managed method being called is null]

		        System.Boolean boolean5 = .AddSharedComponentData<ProjectM.Terrain.TerrainChunkShared>()

		        Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.BaseBlockVariantBuffer> dynamicBuffer2 = .AddBuffer<ProjectM.Terrain.BaseBlockVariantBuffer>()

		        if (local5 >= )
                    goto INSN_181804D0B
                endif
		        ulong local28 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		          = local6.
		        local5 += 1

		        Unity.Entities.Entity primaryEntity = .GetPrimaryEntity()

		        ProjectM.Terrain.BlockSetConversion.AddPrefabComponnets()

		        UnityEngine.Vector3 up = UnityEngine.Vector3.up
		        System.Single single = up.z

		        [instruction error - managed method being called is null]
		          = single.

		        Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.AxisAngle()

		        Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.BaseBlockVariantBuffer> buffer = .GetBuffer<ProjectM.Terrain.BaseBlockVariantBuffer>()

		        System.Int32 int32 = .Add()
		        local5 += 1

		        INSN_181804D0B:

		        Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.BlocksetBaseBlocks> buffer2 = .GetBuffer<ProjectM.Terrain.BlocksetBaseBlocks>()

		        System.Int32 int322 = .Add()
		    endif
            

		    .Dispose()

		    if (local47 != 0)
                goto INSN_181804DE2
            endif
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_181804DE2:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockSetConversion
	static System.Void AddEditorData(Unity.Entities.Entity terrainPrefabEntity, Unity.Entities.EntityManager dstManager, ProjectM.Terrain.FullBlocksetDefinition tileSet)



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockSetConversion
	static System.Void AddPrefabComponnets(GameObjectConversionSystem conversionSystem, UnityEngine.GameObject prefab)
		ulong local2 = 0
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(prefab, local4) //(Object x, Object y)

		if (boolean == False)

		    Unity.Entities.Entity primaryEntity = conversionSystem.GetPrimaryEntity(prefab) //(Object uobject)

		    Unity.Entities.EntityManager dstEntityManager = conversionSystem.DstEntityManager

		    System.Boolean boolean2 = .AddComponent<ProjectM.Terrain.ParentTerrain>(primaryEntity) //(Entity entity)

		    UnityEngine.Transform transform = prefab.transform
		    ulong local13 = 0

		    ProjectM.Terrain.TerrainChunk middleOfTheWorld = ProjectM.Terrain.TerrainChunk.MiddleOfTheWorld

		    [instruction error - managed method being called is null]

		    ProjectM.Terrain.RecursiveComponentAttaching.AttachRecursiveSharedComponent<ProjectM.Terrain.TerrainChunkShared>()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockSetConversion
	System.Void .ctor()

		base..ctor()
		return


