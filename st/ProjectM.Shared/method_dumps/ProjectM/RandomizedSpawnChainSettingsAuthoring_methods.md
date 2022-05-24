Type: RandomizedSpawnChainSettingsAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainSettingsAuthoring
	ProjectM.PrefabGUID get_PrefabGuid()
		System.String _Guid = this._Guid

		ProjectM.PrefabGUID prefabGUID = ProjectM.PrefabGUID.FromGuidString(_Guid) //(String assetGuid)
		return prefabGUID



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainSettingsAuthoring
	System.Void Convert(Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.Entity entity = conversionSystem.CreateAdditionalEntity(this) //(Object uobject)
		System.String _Guid = this._Guid

		ProjectM.PrefabGUID prefabGUID = ProjectM.PrefabGUID.FromGuidString(_Guid) //(String assetGuid)
		System.Int32 local10 = prefabGUID.GuidHash

		System.Boolean boolean = .AddComponentData<ProjectM.PrefabGUID>()
		ulong local12 = 0

		System.Boolean boolean2 = .AddComponentData<Unity.Entities.Prefab>(entity, local12) //(Entity entity, T componentData)
		System.String _Guid2 = this._Guid

		ProjectM.PrefabGUID prefabGUID2 = ProjectM.PrefabGUID.FromGuidString(_Guid2) //(String assetGuid)
		System.Int32 local17 = prefabGUID2.GuidHash

		ProjectM.AssetGuid assetGuid = ProjectM.AssetGuid.FromString()

		System.String name = base.name

		GameDataConversionUtilities.RegisterPrefab()
		System.Int32 3 = 3

		..ctor(3, 0x10000) //(Allocator allocator, Int32 chunkSize)

		ProjectM.RandomizedSpawnChainSettingsBlobAsset randomizedSpawnChainSettingsBlobAsset = .ConstructRoot<ProjectM.RandomizedSpawnChainSettingsBlobAsset>()
		System.Collections.Generic.List`1<ProjectM.RandomizedSpawnChainSettingsAuthoring/ChainGroup> groups = this.Groups

		Unity.Entities.BlobBuilderArray`1<ProjectM.RandomizedSpawnChainSettingsBlobAsset/Group> blobBuilderArray = .Allocate<ProjectM.RandomizedSpawnChainSettingsBlobAsset/Group>()
		ulong local34 = 0

		while (local4 < )
		    System.Collections.Generic.List`1<ProjectM.RandomizedSpawnChainSettingsAuthoring/ChainGroup> groups2 = this.Groups
		    ulong local36 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = groups2._items
		    T t = _items[local4]

		    ProjectM.RandomizedSpawnChainSettingsBlobAsset/Group item = .Item
		      = .
		      = local4.

		    Unity.Entities.BlobBuilderArray`1<ProjectM.RandomizedSpawnChainSettingsBlobAsset/SpawnChain> blobBuilderArray2 = .Allocate<ProjectM.RandomizedSpawnChainSettingsBlobAsset/SpawnChain>()
		    ulong local43 = 0
		      = .
		    ulong local44 = 0
		    ulong local45 = 0

		    [instruction error - managed method being called is null]
		    System.Void* local46 = blobBuilderArray2.m_data
		      = blobBuilderArray2.

		    if (local45 != 0)

		        [instruction error - managed method being called is null]
		        System.Void* local48 = blobBuilderArray2.m_data
		          = blobBuilderArray2.
		    endif
            

		    ProjectM.RandomizedSpawnChainSettingsBlobAsset/SpawnChain item2 = .Item
		    item2.Prefab = local46
		    local4 += 1
		      = .
		    item.GroupWeight = constant47
		    item.TotalChainWeight = local43
		    local4 += 1
		    ulong local50 = 0
		endwhile
        
		randomizedSpawnChainSettingsBlobAsset.TotalGroupWeight = local34

		Unity.Entities.BlobAssetReference`1<ProjectM.RandomizedSpawnChainSettingsBlobAsset> blobAssetReference = .CreateBlobAssetReference<ProjectM.RandomizedSpawnChainSettingsBlobAsset>(4) //(Allocator allocator)

		System.Boolean boolean3 = .AddComponentData<ProjectM.RandomizedSpawnChainSettings>()

		.Dispose()

		if (local53 != 0)
            goto INSN_181208DE5
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_181208DE5:



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainSettingsAuthoring
	System.Void .ctor()

		base..ctor()
		return


