Type: WallpaperAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.WallpaperAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0

		Unity.Entities.DynamicBuffer`1<ProjectM.WallpaperInstanceBuffer> dynamicBuffer = .AddBuffer<ProjectM.WallpaperInstanceBuffer>()
		System.Collections.Generic.List`1<ProjectM.WallpaperStyleData> list = new System.Collections.Generic.List`1<ProjectM.WallpaperStyleData>()

		list..ctor()
		ProjectM.WallpaperAuthoring/WallpaperStyle[] styles = this.Styles

		while (local5 < styles.Length)
		    ProjectM.WallpaperAuthoring/WallpaperStyle wallpaperStyle = styles[local5]
		    System.Byte meshVariationPrefabIndex = wallpaperStyle.MeshVariationPrefabIndex
		    ProjectM.WeakAssetReference`1<UnityEngine.GameObject> parentBlueprint = wallpaperStyle.ParentBlueprint

		    ProjectM.PrefabGUID prefabGUID = parentBlueprint.GetPrefabGUID()
		    ProjectM.WeakAssetReference`1<UnityEngine.GameObject> styleBlueprint = wallpaperStyle.StyleBlueprint

		    ProjectM.PrefabGUID prefabGUID2 = styleBlueprint.GetPrefabGUID()
		    ProjectM.WeakAssetReference`1<UnityEngine.GameObject> meshVariationPrefab = wallpaperStyle.MeshVariationPrefab

		    ProjectM.PrefabGUID prefabGUID3 = meshVariationPrefab.GetPrefabGUID()

		    list.Add()
		    local5 += 1
		    ProjectM.WallpaperAuthoring/WallpaperStyle[] styles2 = this.Styles
		endwhile
        
		System.Int32 3 = 3
		System.Int64 local22 = 0x10000

		..ctor(3, local22) //(Allocator allocator, Int32 chunkSize)

		ProjectM.WallpaperStyleBlob wallpaperStyleBlob = .ConstructRoot<ProjectM.WallpaperStyleBlob>()
		ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent>[] meshVariationPrefabs = this.MeshVariationPrefabs
		System.Int32 length = meshVariationPrefabs.Length

		Unity.Entities.BlobBuilderArray`1<ProjectM.PrefabGUID> blobBuilderArray = .Allocate<ProjectM.PrefabGUID>()
		ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent>[] meshVariationPrefabs2 = this.MeshVariationPrefabs
		System.Int32 length2 = meshVariationPrefabs2.Length

		if (local5 >= length2)
            goto INSN_184A6EA53
        endif
		ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent> weakAssetReference = meshVariationPrefabs2[local5]

		ProjectM.PrefabGUID item = .Item

		ProjectM.PrefabGUID prefabGUID4 = weakAssetReference.GetPrefabGUID()
		item.GuidHash = prefabGUID4
		local5 += 1

		INSN_184A6EA53:

		Unity.Entities.BlobBuilderArray`1<ProjectM.WallpaperStyleData> blobBuilderArray2 = .Allocate<ProjectM.WallpaperStyleData>()

		while (local5 < )

		    ProjectM.WallpaperStyleData item2 = .Item
		    ulong local40 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    local5 += 2
		    local5 += local5
		    item2.ParentBlueprintGUID = constant54
		    local5 += 1
		endwhile
        

		Unity.Entities.BlobAssetReference`1<ProjectM.WallpaperStyleBlob> blobAssetReference = .CreateBlobAssetReference<ProjectM.WallpaperStyleBlob>()
		ProjectM.ObjectSplits objectSplits = this.ObjectSplits

		System.Boolean boolean = .AddComponentData<ProjectM.WallpaperStyles>()

		.Dispose()

		if (local46 != 0)
            goto INSN_184A6ECBB
        endif

		if (local5 == 4)
            goto INSN_184A6EBE4
        endif

		if (local5 == 2)
            goto INSN_184A6EB9C
        endif

		if (local5 != 1)
            goto INSN_184A6ECC6
        endif

		System.Boolean boolean2 = .AddComponentData<ProjectM.Wallpaper_NotSplit>()

		INSN_184A6EB9C:

		System.Boolean boolean3 = .AddComponentData<ProjectM.Wallpaper_TwoSplits>()

		INSN_184A6EBE4:

		System.Boolean boolean4 = .AddComponentData<ProjectM.Wallpaper_FourSplits>()

		System.Boolean boolean5 = .AddComponent<ProjectM.WallpaperForceDamaged>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.WallpaperAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)
		ProjectM.ObjectSplits objectSplits = this.ObjectSplits

		if (objectSplits != constant6)

		    if (objectSplits != constant7)

		        if (objectSplits == constant8)

		            syncedCollection.Include<ProjectM.Wallpaper_NotSplit>(this) //(StunlockBehaviour componentSource)
		        endif
                
		        return
		    endif
            

		    syncedCollection.Include<ProjectM.Wallpaper_TwoSplits>(this) //(StunlockBehaviour componentSource)
		    return
		endif
        

		syncedCollection.Include<ProjectM.Wallpaper_FourSplits>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.WallpaperAuthoring
	System.Void .ctor()

		base..ctor()
		return


