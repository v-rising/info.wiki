Type: ItemSetAsset


	Generated Pseudocode:

	Declaring Type: ProjectM.ItemSetAsset
	System.Int32 get_GuidHash()
		System.String _Guid = this._Guid

		System.Object object = _Guid.Clone()
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ItemSetAsset
	ProjectM.PrefabGUID GetPrefabGUID()
		System.String _Guid = this._Guid

		System.Object object = _Guid.Clone()
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ItemSetAsset
	System.Void Convert(Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local3 = 0

		Unity.Entities.Entity entity = conversionSystem.CreateAdditionalEntity(this) //(Object uobject)

		System.Boolean boolean = .AddComponent<Unity.Entities.Prefab>(entity) //(Entity entity)
		System.String _Guid = this._Guid

		System.Int32 hashCode = _Guid.GetHashCode()

		System.Boolean boolean2 = .AddComponentData<ProjectM.PrefabGUID>()
		ProjectM.ManagedItemSet managedItemSet = new ProjectM.ManagedItemSet()

		managedItemSet..ctor()

		System.String name = base.name
		managedItemSet.PrefabName = name
		System.Collections.Generic.List`1<ProjectM.ItemSetEntry> list = new System.Collections.Generic.List`1<ProjectM.ItemSetEntry>()

		list..ctor()
		managedItemSet.ItemSetEntries = list
		System.Collections.Generic.List`1<ProjectM.ItemSetAsset/ItemSetEntry> itemSetEntries = this.ItemSetEntries
		ulong local16 = 0
		ulong local17 = 0
		System.Int32 32 = 32

		while (local16 < )
		    ulong local18 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = itemSetEntries._items
		     local20 = _items[]
		      = .

		    System.Boolean boolean3 = UnityEngine.Object.op_Equality()

		    if (boolean3 == False)
		        System.Collections.Generic.List`1<ProjectM.ItemSetEntry> itemSetEntries2 = managedItemSet.ItemSetEntries
		        ulong local25 = 0
		        System.Collections.Generic.List`1<ProjectM.ItemSetAsset/ItemSetEntry> itemSetEntries3 = this.ItemSetEntries
		          = local25.

		        System.String name2 = itemSetEntries3.name
		        System.Collections.Generic.List`1<ProjectM.ItemSetAsset/ItemSetEntry> itemSetEntries4 = this.ItemSetEntries
		        System.Collections.Generic.List`1<ProjectM.ItemSetAsset/ItemSetEntry> itemSetEntries5 = this.ItemSetEntries
		          = name2.
		        System.Int32 m_stringLength = name2.m_stringLength

		        System.Int32 count = m_stringLength.Count

		        itemSetEntries2.Add()
		    endif
            
		    System.Collections.Generic.List`1<ProjectM.ItemSetAsset/ItemSetEntry> itemSetEntries6 = this.ItemSetEntries
		    local17 += 1
		     += 8
		    local16 = local17
		endwhile
        
		System.String _Guid2 = this._Guid

		[instruction error - managed method being called is null]

		if (itemSetEntries6 == 0)
            goto INSN_184ADCFFC
        endif

		[instruction error - managed method being called is null]

		INSN_184ADCFFC:

		ProjectM.AssetGuid assetGuid = ProjectM.AssetGuid.FromString()
		System.String _Guid3 = this._Guid

		System.Int32 hashCode2 = _Guid3.GetHashCode()

		System.String name3 = base.name

		GameDataConversionUtilities.RegisterPrefab()
		System.String _Guid4 = this._Guid

		System.Int32 hashCode3 = _Guid4.GetHashCode()

		GameDataConversionUtilities.RegisterManagedPrefabData<ProjectM.ManagedItemSet>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ItemSetAsset
	System.Void .ctor()

		base..ctor()
		return


