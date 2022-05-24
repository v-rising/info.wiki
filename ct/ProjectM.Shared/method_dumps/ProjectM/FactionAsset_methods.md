Type: FactionAsset


	Generated Pseudocode:

	Declaring Type: ProjectM.FactionAsset
	ProjectM.PrefabGUID get_PrefabGuid()
		System.String _Guid = this._Guid

		ProjectM.PrefabGUID prefabGUID = ProjectM.PrefabGUID.FromGuidString(_Guid) //(String assetGuid)
		return prefabGUID



	Generated Pseudocode:

	Declaring Type: ProjectM.FactionAsset
	System.Void Convert(Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		ulong local5 = 0

		Unity.Entities.Entity entity = conversionSystem.CreateAdditionalEntity(this) //(Object uobject)
		System.String _Guid = this._Guid

		ProjectM.PrefabGUID prefabGUID = ProjectM.PrefabGUID.FromGuidString(_Guid) //(String assetGuid)
		System.Int32 local11 = prefabGUID.GuidHash

		System.Boolean boolean = .AddComponentData<ProjectM.PrefabGUID>()
		ulong local13 = 0

		System.Boolean boolean2 = .AddComponentData<Unity.Entities.Prefab>(entity, local13) //(Entity entity, T componentData)
		System.Int32 3 = 3

		..ctor(3, 0x10000) //(Allocator allocator, Int32 chunkSize)

		ProjectM.FactionBlobAsset factionBlobAsset = .ConstructRoot<ProjectM.FactionBlobAsset>()
		ProjectM.AggroFactionMultiplier_Editor[] aggroMultipliers = this.AggroMultipliers
		System.Int32 length = aggroMultipliers.Length

		Unity.Entities.BlobBuilderArray`1<ProjectM.AggroFactionMultiplierBufferElement> blobBuilderArray = .Allocate<ProjectM.AggroFactionMultiplierBufferElement>()

		while (local5 < )
		    ProjectM.AggroFactionMultiplier_Editor[] aggroMultipliers2 = this.AggroMultipliers
		    ProjectM.AggroFactionMultiplier_Editor aggroFactionMultiplier_Editor = aggroMultipliers2[local5]
		    ProjectM.FactionAsset faction = aggroFactionMultiplier_Editor.Faction
		    ProjectM.FactionEnum membership = faction.Membership
		    System.Single multiplier = aggroFactionMultiplier_Editor.Multiplier

		    ProjectM.AggroFactionMultiplierBufferElement item = .Item
		    item.Faction = membership
		    local5 += 1
		endwhile
        
		StunLocalization.LocalizationKey name = this.Name
		factionBlobAsset.Name = name
		ProjectM.FactionEnum membership2 = this.Membership
		factionBlobAsset.Membership = membership2
		ProjectM.FactionEnum friendly = this.Friendly
		factionBlobAsset.Friendly = friendly
		ProjectM.FactionEnum neutral = this.Neutral
		factionBlobAsset.Neutral = neutral
		ProjectM.FactionEnum hostile = this.Hostile
		factionBlobAsset.Hostile = hostile

		Unity.Entities.BlobAssetReference`1<ProjectM.FactionBlobAsset> blobAssetReference = .CreateBlobAssetReference<ProjectM.FactionBlobAsset>(4) //(Allocator allocator)

		System.Boolean boolean3 = .AddComponentData<ProjectM.Faction>()

		System.String name2 = base.name
		System.String _Guid2 = this._Guid

		ProjectM.PrefabGUID prefabGUID2 = ProjectM.PrefabGUID.FromGuidString(_Guid2) //(String assetGuid)
		System.Int32 local40 = prefabGUID2.GuidHash

		ProjectM.AssetGuid assetGuid = ProjectM.AssetGuid.FromString()

		GameDataConversionUtilities.RegisterPrefab()

		.Dispose()

		if (local49 != 0)
            goto INSN_1829D4453
        endif
		return
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1829D4453:



	Generated Pseudocode:

	Declaring Type: ProjectM.FactionAsset
	System.Void .ctor()

		base..ctor()
		return


