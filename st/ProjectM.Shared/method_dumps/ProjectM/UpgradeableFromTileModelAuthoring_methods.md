Type: UpgradeableFromTileModelAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.UpgradeableFromTileModelAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 3 = 3

		..ctor(3, 0x10000) //(Allocator allocator, Int32 chunkSize)

		ProjectM.UpgradeableFromTileModelData upgradeableFromTileModelData = .ConstructRoot<ProjectM.UpgradeableFromTileModelData>()
		System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent>> fromPrefabs = this.FromPrefabs

		Unity.Entities.BlobBuilderArray`1<ProjectM.PrefabGUID> blobBuilderArray = .Allocate<ProjectM.PrefabGUID>()

		while (local5 < )

		    ProjectM.PrefabGUID item = .Item
		    System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent>> fromPrefabs2 = this.FromPrefabs
		    ulong local15 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    if ("{il2cpp array field local16->}" == 0)
		        ulong local17 = 0

		        [instruction error - managed method being called is null]
		        item.GuidHash = local5
		        local5 += 1
		    endwhile
            
		    goto INSN_180FE7385
            
		    System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent>> fromPrefabs3 = this.FromPrefabs
		      = local5.

		    ProjectM.PrefabGUID prefabGUID = ProjectM.PrefabGUID.FromGuidString()
		    item.GuidHash = prefabGUID
		    local5 += 1

		    INSN_180FE7385:
		    System.Boolean requireUpgradingToBuild = this.RequireUpgradingToBuild
		    upgradeableFromTileModelData.RequireUpgradingToBuild = requireUpgradingToBuild

		    Unity.Entities.BlobAssetReference`1<ProjectM.UpgradeableFromTileModelData> blobAssetReference = .CreateBlobAssetReference<ProjectM.UpgradeableFromTileModelData>(4) //(Allocator allocator)

		    System.Boolean boolean = .AddComponentData<ProjectM.UpgradeableFromTileModel>()

		    .Dispose()

		    if (local24 != 0)
                goto INSN_180FE7414
            endif
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_180FE7414:



	Generated Pseudocode:

	Declaring Type: ProjectM.UpgradeableFromTileModelAuthoring
	System.Void .ctor()
		this.RequireUpgradingToBuild = True

		base..ctor()
		return


