Type: ItemDataDropGroupAsset


	Generated Pseudocode:

	Declaring Type: ProjectM.ItemDataDropGroupAsset
	System.Int32 get_GuidHash()
		System.String _Guid = this._Guid

		System.Object object = _Guid.Clone()
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ItemDataDropGroupAsset
	ProjectM.PrefabGUID GetPrefabGUID()
		System.String _Guid = this._Guid

		System.Object object = _Guid.Clone()
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ItemDataDropGroupAsset
	System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset/ItemDataDropItemEntry> GetAllItems(System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset> checkedGroups)
		ulong local3 = 0

		if (checkedGroups == 0)
		    System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset> list = new System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset>()

		    list..ctor()
		endif
        
		System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset/ItemDataDropItemEntry> list2 = new System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset/ItemDataDropItemEntry>()

		list2..ctor()
		System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset/ItemDataDropItemEntry> items = this.Items

		list2.AddRange(items) //(IEnumerable`1 collection)
		System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset> sharedGroups = this.SharedGroups

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_184ADB0DC
        endif

		System.Boolean boolean2 = checkedGroups.Contains(local3) //(T item)

		if (boolean2 != False)
            goto INSN_184ADB062
        endif

		checkedGroups.Add(local3) //(T item)
		ulong local14 = 0

		System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset/ItemDataDropItemEntry> allItems = local3.GetAllItems(local14) //(List`1 checkedGroups)

		list2.AddRange(allItems) //(IEnumerable`1 collection)

		INSN_184ADB0DC:

		.Dispose()

		if (local16 != 0)
            goto INSN_184ADB13D
        endif
		return list2
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184ADB13D:



	Generated Pseudocode:

	Declaring Type: ProjectM.ItemDataDropGroupAsset
	System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset/ItemDataDropUnitEntry> GetAllUnits(System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset> checkedGroups)
		ulong local3 = 0

		if (checkedGroups == 0)
		    System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset> list = new System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset>()

		    list..ctor()
		endif
        
		System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset/ItemDataDropUnitEntry> list2 = new System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset/ItemDataDropUnitEntry>()

		list2..ctor()
		System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset/ItemDataDropUnitEntry> units = this.Units

		list2.AddRange(units) //(IEnumerable`1 collection)
		System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset> sharedGroups = this.SharedGroups

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_184ADB32C
        endif

		System.Boolean boolean2 = checkedGroups.Contains(local3) //(T item)

		if (boolean2 != False)
            goto INSN_184ADB2B2
        endif

		checkedGroups.Add(local3) //(T item)
		ulong local14 = 0

		System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset/ItemDataDropUnitEntry> allUnits = local3.GetAllUnits(local14) //(List`1 checkedGroups)

		list2.AddRange(allUnits) //(IEnumerable`1 collection)

		INSN_184ADB32C:

		.Dispose()

		if (local16 != 0)
            goto INSN_184ADB38D
        endif
		return list2
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184ADB38D:



	Generated Pseudocode:

	Declaring Type: ProjectM.ItemDataDropGroupAsset
	System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset/ItemDataDropGroupEntry> GetAllGroups(System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset> checkedGroups)
		ulong local3 = 0

		if (checkedGroups == 0)
		    System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset> list = new System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset>()

		    list..ctor()
		endif
        
		System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset/ItemDataDropGroupEntry> list2 = new System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset/ItemDataDropGroupEntry>()

		list2..ctor()
		System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset/ItemDataDropGroupEntry> groups = this.Groups

		list2.AddRange(groups) //(IEnumerable`1 collection)
		System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset> sharedGroups = this.SharedGroups

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_184ADAE8D
        endif

		System.Boolean boolean2 = checkedGroups.Contains(local3) //(T item)

		if (boolean2 != False)
            goto INSN_184ADAE12
        endif

		checkedGroups.Add(local3) //(T item)

		System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset/ItemDataDropGroupEntry> allGroups = local3.GetAllGroups(checkedGroups) //(List`1 checkedGroups)

		list2.AddRange(allGroups) //(IEnumerable`1 collection)

		INSN_184ADAE8D:

		.Dispose()

		if (local15 != 0)
            goto INSN_184ADAEEE
        endif
		return list2
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184ADAEEE:



	Generated Pseudocode:

	Declaring Type: ProjectM.ItemDataDropGroupAsset
	System.Void Convert(Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.Entity entity = conversionSystem.CreateAdditionalEntity(this) //(Object uobject)
		System.String _Guid = this._Guid

		System.Int32 hashCode = _Guid.GetHashCode()

		System.Boolean boolean = .AddComponentData<ProjectM.ItemDataDropGroup>()
		ProjectM.ManagedDataDropGroup managedDataDropGroup = new ProjectM.ManagedDataDropGroup()

		managedDataDropGroup..ctor()
		ProjectM.ItemDataDropGroupAsset/ItemDataDropGroupUI uIInfo = this.UIInfo
		UnityEngine.Sprite icon = uIInfo.Icon
		managedDataDropGroup.Icon = icon
		ProjectM.ItemDataDropGroupAsset/ItemDataDropGroupUI uIInfo2 = this.UIInfo
		StunLocalization.LocalizationKey dropGroupName = uIInfo2.DropGroupName
		managedDataDropGroup.Name = dropGroupName
		System.String _Guid2 = this._Guid

		System.Int32 hashCode2 = _Guid2.GetHashCode()

		GameDataConversionUtilities.RegisterManagedPrefabData<ProjectM.ManagedDataDropGroup>()

		Unity.Entities.DynamicBuffer`1<ProjectM.ItemDataDropGroupBuffer> dynamicBuffer = .AddBuffer<ProjectM.ItemDataDropGroupBuffer>()
		ulong local21 = 0

		System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset/ItemDataDropItemEntry> allItems = this.GetAllItems(local21) //(List`1 checkedGroups)

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 != False)
		      = local3.

		    [instruction error - managed method being called is null]
		      = local3.
		      = local3.

		    System.Int32 int32 = .Add()
		endif
        
		local4 += 1

		.Dispose()

		if (constant59 != 0)
            goto INSN_184ADAC2E
        endif

		if (local4 == 0)
            goto INSN_184ADA837
        endif
		System.Int32 -1 = 4294967295

		INSN_184ADA837:
		ulong local33 = 0

		System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset/ItemDataDropUnitEntry> allUnits = .GetAllUnits(local33) //(List`1 checkedGroups)

		System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		System.Boolean boolean3 = .MoveNext()

		if (boolean3 == False)
            goto INSN_184ADA926
        endif
		  = local3.

		[instruction error - managed method being called is null]
		  = local3.
		  = local3.

		System.Int32 int322 = .Add()

		INSN_184ADA926:
		local31 += 1

		.Dispose()

		if (entity != 0)
            goto INSN_184ADAC44
        endif

		if (local31 == 0)
            goto INSN_184ADA996
        endif
		System.Int32 local44 = local31 - 1

		INSN_184ADA996:
		ulong local46 = 0

		System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset/ItemDataDropGroupEntry> allGroups = .GetAllGroups(local46) //(List`1 checkedGroups)

		System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()

		System.Boolean boolean4 = .MoveNext()

		if (boolean4 == False)
            goto INSN_184ADAA74
        endif
		  = local3.

		[instruction error - managed method being called is null]
		  = local3.

		System.Int32 int323 = .Add()

		INSN_184ADAA74:
		int323 = local44
		ulong local56 = 0

		.Dispose()

		if (entity != 0)
            goto INSN_184ADAC5A
        endif
		  = int323.

		System.Boolean boolean5 = .AddComponentData<ProjectM.PrefabGUID>()

		System.Boolean boolean6 = .AddComponent<Unity.Entities.Prefab>(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		if (boolean6 == False)
            goto INSN_184ADAB2C
        endif

		[instruction error - managed method being called is null]

		INSN_184ADAB2C:

		ProjectM.AssetGuid assetGuid = ProjectM.AssetGuid.FromString()
		  = assetGuid.
		System.Int32 local63 = assetGuid._a

		System.String name = .name

		GameDataConversionUtilities.RegisterPrefab()
		  = name.

		GameDataConversionUtilities.RegisterDataEvent<ProjectM.ItemDataDropGroup>()
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184ADAC2E:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184ADAC44:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184ADAC5A:



	Generated Pseudocode:

	Declaring Type: ProjectM.ItemDataDropGroupAsset
	System.Void ProjectM.Shared.IChunkSummaryDataSource.FillTree(ProjectM.Shared.ChunkSummaryBuilder summary)



	Generated Pseudocode:

	Declaring Type: ProjectM.ItemDataDropGroupAsset
	System.Void .ctor()

		base..ctor()
		return


