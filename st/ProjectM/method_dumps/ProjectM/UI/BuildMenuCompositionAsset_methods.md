Type: BuildMenuCompositionAsset


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuCompositionAsset
	ProjectM.PrefabGUID get_PrefabGuid()
		System.String _Guid = this._Guid

		ProjectM.PrefabGUID prefabGUID = ProjectM.PrefabGUID.FromGuidString(_Guid) //(String assetGuid)
		return prefabGUID



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuCompositionAsset
	System.Void Convert(Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.Entity entity = conversionSystem.CreateAdditionalEntity(this) //(Object uobject)
		System.String _Guid = this._Guid

		ProjectM.PrefabGUID prefabGUID = ProjectM.PrefabGUID.FromGuidString(_Guid) //(String assetGuid)
		System.Int32 local10 = prefabGUID.GuidHash

		System.Boolean boolean = .AddComponentData<ProjectM.PrefabGUID>()

		System.Boolean boolean2 = .AddComponent<Unity.Entities.Prefab>(entity) //(Entity entity)
		System.Collections.Generic.List`1<ProjectM.UI.ManagedBuildMenuCategoryData> list = new System.Collections.Generic.List`1<ProjectM.UI.ManagedBuildMenuCategoryData>()

		list..ctor()
		System.Int32 2 = 2
		System.Int64 local15 = 0x10000

		..ctor(2, local15) //(Allocator allocator, Int32 chunkSize)

		ProjectM.UI.BuildMenuCompositionBlob buildMenuCompositionBlob = .ConstructRoot<ProjectM.UI.BuildMenuCompositionBlob>()
		ProjectM.UI.BuildMenuCategoryAsset[] categories = this.Categories
		System.Func`2<ProjectM.UI.BuildMenuCategoryAsset,System.Boolean> <>9__4_0 = ProjectM.UI.BuildMenuCompositionAsset/<>c.<>9__4_0

		if (<>9__4_0 == 0)
		    ProjectM.UI.BuildMenuCompositionAsset/<>c <>c = ProjectM.UI.BuildMenuCompositionAsset/<>c.<>9
		    System.Func`2<ProjectM.UI.BuildMenuCategoryAsset,System.Boolean> func = new System.Func`2<ProjectM.UI.BuildMenuCategoryAsset,System.Boolean>()

		    func..ctor(<>c, {'<Convert>b__4_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.UI.BuildMenuCompositionAsset/<>c.<>9 = func
		endif
        

		System.Collections.Generic.IEnumerable`1<ProjectM.UI.BuildMenuCategoryAsset> iEnumerable = System.Linq.Enumerable.Where<ProjectM.UI.BuildMenuCategoryAsset>(categories, <>9__4_0) //(IEnumerable`1 source, Func`2 predicate)

		ProjectM.UI.BuildMenuCategoryAsset[] buildMenuCategoryAssetArray = System.Linq.Enumerable.ToArray<ProjectM.UI.BuildMenuCategoryAsset>(iEnumerable) //(IEnumerable`1 source)
		System.Int32 length = buildMenuCategoryAssetArray.Length

		Unity.Entities.BlobBuilderArray`1<ProjectM.UI.BuildMenuCategoryBlob> blobBuilderArray = .Allocate<ProjectM.UI.BuildMenuCategoryBlob>()

		if (local4 >= buildMenuCategoryAssetArray.Length)
            goto INSN_1847C06E5
        endif
		ProjectM.UI.BuildMenuCategoryAsset buildMenuCategoryAsset = buildMenuCategoryAssetArray[local4]

		ProjectM.UI.BuildMenuCategoryBlob item = .Item
		ProjectM.UI.BuildMenuCategoryAsset/Tag[] tags = buildMenuCategoryAsset.Tags
		System.Func`2<ProjectM.UI.BuildMenuCategoryAsset/Tag,System.Boolean> <>9__4_1 = ProjectM.UI.BuildMenuCompositionAsset/<>c.<>9__4_1

		if (<>9__4_1 != 0)
            goto INSN_1847C0352
        endif
		ProjectM.UI.BuildMenuCompositionAsset/<>c <>c2 = ProjectM.UI.BuildMenuCompositionAsset/<>c.<>9
		System.Func`2<ProjectM.UI.BuildMenuCategoryAsset/Tag,System.Boolean> func2 = new System.Func`2<ProjectM.UI.BuildMenuCategoryAsset/Tag,System.Boolean>()

		func2..ctor(<>c2, {'<Convert>b__4_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 16
		ProjectM.UI.BuildMenuCompositionAsset/<>c.<>9 = func2

		INSN_1847C0352:

		System.Collections.Generic.IEnumerable`1<ProjectM.UI.BuildMenuCategoryAsset/Tag> iEnumerable2 = System.Linq.Enumerable.Where<ProjectM.UI.BuildMenuCategoryAsset/Tag>(tags, func2) //(IEnumerable`1 source, Func`2 predicate)

		ProjectM.UI.BuildMenuCategoryAsset/Tag[] tagArray = System.Linq.Enumerable.ToArray<ProjectM.UI.BuildMenuCategoryAsset/Tag>(iEnumerable2) //(IEnumerable`1 source)
		System.Int32 length2 = tagArray.Length

		Unity.Entities.BlobBuilderArray`1<ProjectM.UI.BuildMenuTagBlob> blobBuilderArray2 = .Allocate<ProjectM.UI.BuildMenuTagBlob>()
		System.Collections.Generic.List`1<ProjectM.UI.ManagedBuildMenuTagData> list2 = new System.Collections.Generic.List`1<ProjectM.UI.ManagedBuildMenuTagData>()

		list2..ctor()

		if (local4 < tagArray.Length)
		    ProjectM.UI.BuildMenuCategoryAsset/Tag tag = tagArray[local4]

		    ProjectM.UI.BuildMenuTagBlob item2 = .Item
		    UnityEngine.Object[] structures = tag.Structures
		    System.Func`2<UnityEngine.Object,System.Boolean> <>9__4_2 = ProjectM.UI.BuildMenuCompositionAsset/<>c.<>9__4_2

		    if (<>9__4_2 == 0)
		        ProjectM.UI.BuildMenuCompositionAsset/<>c <>c3 = ProjectM.UI.BuildMenuCompositionAsset/<>c.<>9
		        System.Func`2<UnityEngine.Object,System.Boolean> func3 = new System.Func`2<UnityEngine.Object,System.Boolean>()

		        func3..ctor(<>c3, {'<Convert>b__4_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		         += 24
		        ProjectM.UI.BuildMenuCompositionAsset/<>c.<>9 = func3
		    endif
            

		    System.Collections.Generic.IEnumerable`1<UnityEngine.Object> iEnumerable3 = System.Linq.Enumerable.Where<UnityEngine.Object>(structures, <>9__4_2) //(IEnumerable`1 source, Func`2 predicate)

		    UnityEngine.Object[] objectArray = System.Linq.Enumerable.ToArray<UnityEngine.Object>(iEnumerable3) //(IEnumerable`1 source)
		    UnityEngine.Object[] structures2 = tag.Structures
		    System.Int32 length3 = structures2.Length

		    Unity.Entities.BlobBuilderArray`1<ProjectM.UI.BuildMenuStructureBlob> blobBuilderArray3 = .Allocate<ProjectM.UI.BuildMenuStructureBlob>()
		    ulong local53 = 0

		    if (local53 < objectArray.Length)
		        UnityEngine.Object object = objectArray[local53]

		        ProjectM.UI.BuildMenuStructureBlob item3 = .Item

		        .AddStructure(object, item3, local3) //(Object structure, BuildMenuStructureBlob& structureBlob, BlobBuilder blobBuilder)
		        local53 += 1
		    endwhile
            
		    goto INSN_1847C0897
            
		    ProjectM.UI.ManagedBuildMenuTagData managedBuildMenuTagData = new ProjectM.UI.ManagedBuildMenuTagData()

		    managedBuildMenuTagData..ctor()
		    ProjectM.UI.BuildMenuTagAsset tagAsset = tag.TagAsset
		    StunLocalization.LocalizationKey name = tagAsset.Name
		    managedBuildMenuTagData.Name = name
		    ProjectM.UI.BuildMenuTagAsset tagAsset2 = tag.TagAsset
		    UnityEngine.Sprite icon = tagAsset2.Icon
		    managedBuildMenuTagData.Icon = icon

		    list2.Add(managedBuildMenuTagData) //(T item)
		    local4 += 1
		endwhile
        
		goto INSN_1847C08BA
        
		ProjectM.UI.ManagedBuildMenuCategoryData managedBuildMenuCategoryData = new ProjectM.UI.ManagedBuildMenuCategoryData()

		managedBuildMenuCategoryData..ctor()
		StunLocalization.LocalizationKey name2 = buildMenuCategoryAsset.Name
		managedBuildMenuCategoryData.Name = name2
		UnityEngine.Sprite icon2 = buildMenuCategoryAsset.Icon
		managedBuildMenuCategoryData.Icon = icon2

		ProjectM.UI.ManagedBuildMenuTagData[] managedBuildMenuTagDataArray = list2.ToArray()
		managedBuildMenuCategoryData.TagDatas = managedBuildMenuTagDataArray

		list.Add(managedBuildMenuCategoryData) //(T item)
		local4 += 1

		INSN_1847C06E5:

		Unity.Entities.BlobAssetReference`1<ProjectM.UI.BuildMenuCompositionBlob> blobAssetReference = .CreateBlobAssetReference<ProjectM.UI.BuildMenuCompositionBlob>()

		System.Boolean boolean3 = .AddComponentData<ProjectM.UI.BuildMenuComposition>()
		ProjectM.UI.ManagedBuildMenuCompositionData managedBuildMenuCompositionData = new ProjectM.UI.ManagedBuildMenuCompositionData()

		managedBuildMenuCompositionData..ctor()

		ProjectM.UI.ManagedBuildMenuCategoryData[] managedBuildMenuCategoryDataArray = list.ToArray()
		managedBuildMenuCompositionData.CategoryDatas = managedBuildMenuCategoryDataArray

		ProjectM.PrefabGUID prefabGUID2 = ProjectM.PrefabGUID.FromGuidString()
		System.Int32 local75 = prefabGUID2.GuidHash

		GameDataConversionUtilities.RegisterManagedPrefabData<ProjectM.UI.ManagedBuildMenuCompositionData>()

		ProjectM.PrefabGUID prefabGUID3 = ProjectM.PrefabGUID.FromGuidString()
		System.Int32 local78 = prefabGUID3.GuidHash

		ProjectM.AssetGuid assetGuid = ProjectM.AssetGuid.FromString()

		System.String name3 = .name

		GameDataConversionUtilities.RegisterPrefab()

		.Dispose()

		if (local88 != 0)
            goto INSN_1847C08DE
        endif
		return
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1847C0897:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1847C08BA:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1847C08DE:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuCompositionAsset
	System.Void AddStructure(UnityEngine.Object structure, ProjectM.UI.BuildMenuStructureBlob& structureBlob, Unity.Entities.BlobBuilder blobBuilder)
		ulong local5 = 0
		ulong local6 = 0

		if (structure != 0)
		    //UNKNOWN CLASS OFFSET READ HERE

		    if ( == BuildMenuGroupAsset)
		    else
		        ulong local8 = 0
		    endif
            

		    if (structure != 0)
                goto INSN_1847BFA9B
            endif

		    if (structure == 0)
                goto INSN_1847BFA88
            endif

		    ProjectM.BlueprintDataComponent component = structure.GetComponent<ProjectM.BlueprintDataComponent>()
		    ulong local11 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(component, local11) //(Object x, Object y)

		    if (boolean == False)
                goto INSN_1847BFA88
            endif

		    Unity.Entities.BlobBuilderArray`1<ProjectM.PrefabGUID> blobBuilderArray = .Allocate<ProjectM.PrefabGUID>()
		    ulong local17 = 0

		    ProjectM.PrefabGUID item = .Item

		    ProjectM.PrefabGuidComponent component2 = structure.GetComponent<ProjectM.PrefabGuidComponent>()

		    System.Int32 count = component2.Count
		    item.GuidHash = count
		endif
        
		return

		INSN_1847BFA9B:

		ProjectM.PrefabGUID prefabGUID = ProjectM.PrefabGUID.FromGuidString()
		structureBlob.GroupPrefabGuid = prefabGUID
		System.Collections.Generic.List`1<ProjectM.PrefabGUID> list = new System.Collections.Generic.List`1<ProjectM.PrefabGUID>()

		list..ctor()

		if (local6 >= )
            goto INSN_1847BFD3E
        endif
		ulong local26 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(local6, local26) //(Object x, Object y)

		if (boolean2 != False)
            goto INSN_1847BFD36
        endif

		ProjectM.PrefabGuidComponent component3 = local6.GetComponent<ProjectM.PrefabGuidComponent>()

		System.Int32 count2 = component3.Count

		list.Add()
		  = local6.

		if (structureBlob == 0)
            goto INSN_1847BFD36
        endif
		System.Func`2<ProjectM.WeakAssetReference`1<ProjectM.BlueprintDataComponent>,System.Boolean> <>9__5_0 = ProjectM.UI.BuildMenuCompositionAsset/<>c.<>9__5_0

		if (<>9__5_0 != 0)
            goto INSN_1847BFC29
        endif
		ProjectM.UI.BuildMenuCompositionAsset/<>c <>c = ProjectM.UI.BuildMenuCompositionAsset/<>c.<>9
		System.Func`2<ProjectM.WeakAssetReference`1<ProjectM.BlueprintDataComponent>,System.Boolean> func = new System.Func`2<ProjectM.WeakAssetReference`1<ProjectM.BlueprintDataComponent>,System.Boolean>()

		func..ctor(<>c, {'<AddStructure>b__5_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 32
		ProjectM.UI.BuildMenuCompositionAsset/<>c.<>9 = func

		INSN_1847BFC29:

		System.Collections.Generic.IEnumerable`1<ProjectM.WeakAssetReference`1<ProjectM.BlueprintDataComponent>> iEnumerable = System.Linq.Enumerable.Where<ProjectM.WeakAssetReference`1<ProjectM.BlueprintDataComponent>>()

		if (iEnumerable != 0)

		    [instruction error - managed method being called is null]

		    list.Add()
		endwhile
        
		goto INSN_1847BFDE5
        
		local6 += 1
		ulong local40 = 0

		if (iEnumerable == 0)
            goto INSN_1847BFD14
        endif

		INSN_1847BFD14:

		if (local6 != 0)
            goto INSN_1847BFDEB
        endif

		if (local6 == 0)
            goto INSN_1847BFD36
        endif
		System.Int32 -1 = 4294967295

		INSN_1847BFD36:
		local6 += 1

		INSN_1847BFD3E:
		 += 4

		Unity.Entities.BlobBuilderArray`1<ProjectM.PrefabGUID> blobBuilderArray2 = .Allocate<ProjectM.PrefabGUID>()
		System.Int64 local47 = 32

		if (local40 < )

		    ProjectM.PrefabGUID item2 = .Item
		    ulong local49 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = list._items
		     local51 = _items[local47]
		    item2.GuidHash = local51
		    local40 += 1
		    local47 += 4
		    throw new System.NullReferenceException()

		    INSN_1847BFDEB:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuCompositionAsset
	System.Void .ctor()

		base..ctor()
		return


