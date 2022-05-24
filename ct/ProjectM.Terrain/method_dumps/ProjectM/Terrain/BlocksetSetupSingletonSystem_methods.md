Type: BlocksetSetupSingletonSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlocksetSetupSingletonSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.BlocksetAsset>()
		local1[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.Exclude<ProjectM.Terrain.ChunkBlocksetLookup>()
		local1[1] = componentType2

		[instruction error - managed method being called is null]
		this._BlocksetQuery = constant15

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._BlocksetSingleton = constant19
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlocksetSetupSingletonSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlocksetSetupSingletonSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0

		System.Boolean boolean = .HasSingleton()

		if (boolean == False)
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		    ProjectM.Terrain.BlocksetAsset[] blocksetAssetArray = .ToComponentDataArray<ProjectM.Terrain.BlocksetAsset>()

		    if ( != local2)
		        ProjectM.Terrain.BlocksetAsset local8 = blocksetAssetArray[0]
		        ProjectM.Terrain.BlockSetData rawBlockset = local8.RawBlockset
		        System.Collections.Generic.List`1<ProjectM.Terrain.PersistentTileType> persistentTilesByIndex = rawBlockset.PersistentTilesByIndex
		        ulong local11 = 0
		        System.Int32 4 = 4

		        ..ctor(persistentTilesByIndex, 4) //(List`1 persistentTileTypeByIndex, Allocator allocator)
		        ProjectM.Terrain.BlockSetData rawBlockset2 = local8.RawBlockset
		        System.Collections.Generic.List`1<ProjectM.Terrain.PersistentTileType> persistentBaseTilesByIndex = rawBlockset2.PersistentBaseTilesByIndex
		        ulong local15 = 0
		        System.Int32 4 = 4

		        ..ctor(persistentBaseTilesByIndex, 4) //(List`1 persistentTileTypeByIndex, Allocator allocator)
		        ulong local17 = 0
		        ProjectM.Terrain.BlockSetData rawBlockset3 = local8.RawBlockset

		        ProjectM.Terrain.FullBlocksetDefinition fullBlocksetDefinition = ProjectM.Terrain.FullBlocksetDefinition.Create(rawBlockset3, local11, local15, local17) //(BlockSetData blockSet, TileTypeLookup fullTileTypeLookup, TileTypeLookup baseTileTypeLookup, Boolean disposeCollectionsWithBlockset)
		        System.Collections.Generic.Dictionary`2<System.UInt32,ProjectM.Terrain.FullBlocksetDefinition/BaseBlock> baseBlocks = fullBlocksetDefinition.BaseBlocks

		        System.Int32 count = baseBlocks.Count
		        ulong local22 = 0
		        System.Int32 4 = 4

		        ..ctor(count, 4) //(Int32 capacity, Allocator allocator)
		        ProjectM.Terrain.ChunkBlocksetLookup chunkBlocksetLookup = new ProjectM.Terrain.ChunkBlocksetLookup()

		        chunkBlocksetLookup..ctor()
		        chunkBlocksetLookup.BaseBlockLookup = local22
		        chunkBlocksetLookup.BaseTileTypeLookup = local15
		        chunkBlocksetLookup.BaseTileTypeLookup.TypeToIndex = local15
		        chunkBlocksetLookup.FullTileTypeLookup = local11
		        chunkBlocksetLookup.FullTileTypeLookup.TypeToIndex = local11

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        Unity.Entities.EntityManagerManagedComponentExtensions.AddComponentData<ProjectM.Terrain.ChunkBlocksetLookup>()

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.BlocksetBaseBlocks> buffer = .GetBuffer<ProjectM.Terrain.BlocksetBaseBlocks>()

		        System.Int32 length = .Length

		        if (local2 < length)

		            T item = .Item
		              = .

		            .set_Item()
		            local2 += 1
		        endif
                

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        System.Boolean boolean2 = .AddComponent<ProjectM.Terrain.BlocksetSingleton>()
		    else
		    endif
            
		    throw new System.MissingMethodException()

		    if (constant61 != 0)
                goto INSN_1832D565E
            endif
		endif
        
		return
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1832D565E:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlocksetSetupSingletonSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlocksetSetupSingletonSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


