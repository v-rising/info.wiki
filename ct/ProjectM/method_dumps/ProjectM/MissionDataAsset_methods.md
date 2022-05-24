Type: MissionDataAsset


	Generated Pseudocode:

	Declaring Type: ProjectM.MissionDataAsset
	System.Int32 get_GuidHash()
		System.String _Guid = this._Guid

		System.Object object = _Guid.Clone()
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MissionDataAsset
	ProjectM.PrefabGUID GetPrefabGUID()
		System.String _Guid = this._Guid

		System.Object object = _Guid.Clone()
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MissionDataAsset
	System.Void Convert(Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		Unity.Entities.Entity entity = conversionSystem.CreateAdditionalEntity(this) //(Object uobject)

		System.Boolean boolean = conversionSystem.AddComponent<Unity.Entities.Prefab>(entity) //(Entity entity)
		System.String _Guid = this._Guid

		System.Int32 hashCode = _Guid.GetHashCode()

		System.Boolean boolean2 = _Guid.AddComponentData<ProjectM.MissionData>()
		ProjectM.ManagedMissionData managedMissionData = new ProjectM.ManagedMissionData()

		managedMissionData..ctor()
		StunLocalization.LocalizationKey name = this.Name
		managedMissionData.Name = name
		StunLocalization.LocalizationKey description = this.Description
		managedMissionData.Description = description
		UnityEngine.Sprite icon = this.Icon
		managedMissionData.Icon = icon
		System.String _Guid2 = this._Guid

		System.Int32 hashCode2 = _Guid2.GetHashCode()

		GameDataConversionUtilities.RegisterManagedPrefabData<ProjectM.ManagedMissionData>()

		Unity.Entities.DynamicBuffer`1<ProjectM.DropTableBuffer> dynamicBuffer = conversionSystem.AddBuffer<ProjectM.DropTableBuffer>()
		ProjectM.DropTableDataAsset dropTable = this.DropTable
		ulong local23 = 0

		System.Int32 guidHash = dropTable.GuidHash

		System.Int32 int32 = dropTable.Add(local23) //(T elem)

		Unity.Entities.DynamicBuffer`1<ProjectM.PerksBuffer> dynamicBuffer2 = dropTable.AddBuffer<ProjectM.PerksBuffer>(local23) //(Entity entity)
		ulong local27 = 0
		ulong local28 = 0
		System.Collections.Generic.List`1<ProjectM.PerkDataAsset> perks = this.Perks
		System.Int32 32 = 32

		while (local28 < )
		    ulong local30 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = perks._items
		     local32 = _items[]

		    [instruction error - managed method being called is null]

		    System.Int32 int322 = local32.Add()
		    System.Collections.Generic.List`1<ProjectM.PerkDataAsset> perks2 = this.Perks
		    local27 += 1
		     += 8
		    local28 = local27
		endwhile
        
		System.String _Guid3 = this._Guid

		[instruction error - managed method being called is null]

		if (perks2 == 0)
            goto INSN_182F056AD
        endif

		[instruction error - managed method being called is null]

		INSN_182F056AD:

		ProjectM.AssetGuid assetGuid = ProjectM.AssetGuid.FromString(_Guid3) //(String hexString)
		System.String _Guid4 = this._Guid

		System.Int32 hashCode3 = _Guid4.GetHashCode()

		System.String name2 = base.name

		GameDataConversionUtilities.RegisterPrefab()
		System.String _Guid5 = this._Guid

		System.Int32 hashCode4 = _Guid5.GetHashCode()

		System.Boolean boolean3 = _Guid5.AddComponentData<ProjectM.PrefabGUID>()
		System.String _Guid6 = this._Guid

		System.Int32 hashCode5 = _Guid6.GetHashCode()

		GameDataConversionUtilities.RegisterDataEvent<ProjectM.MissionData>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MissionDataAsset
	System.Void .ctor()

		base..ctor()
		return


