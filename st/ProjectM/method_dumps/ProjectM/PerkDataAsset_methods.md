Type: PerkDataAsset


	Generated Pseudocode:

	Declaring Type: ProjectM.PerkDataAsset
	System.Int32 get_GuidHash()
		System.String _Guid = this._Guid

		System.Object object = _Guid.Clone()
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PerkDataAsset
	ProjectM.PrefabGUID GetPrefabGUID()
		System.String _Guid = this._Guid

		System.Object object = _Guid.Clone()
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PerkDataAsset
	System.Void Convert(Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		Unity.Entities.Entity entity = conversionSystem.CreateAdditionalEntity(this) //(Object uobject)

		System.Boolean boolean = .AddComponent<Unity.Entities.Prefab>(entity) //(Entity entity)
		System.String _Guid = this._Guid

		System.Int32 hashCode = _Guid.GetHashCode()
		System.Single lootValue = this.LootValue
		System.Int32 bonusValue = this.BonusValue

		System.Boolean boolean2 = .AddComponentData<ProjectM.PerkData>()
		ProjectM.ManagedPerkData managedPerkData = new ProjectM.ManagedPerkData()

		managedPerkData..ctor()
		StunLocalization.LocalizationKey name = this.Name
		managedPerkData.Name = name
		ProjectM.UI.LocalizedStringBuilder descriptionBuilder = this.DescriptionBuilder

		ProjectM.UI.LocalizedStringBuilderBase localizedStringBuilderBase = .Convert()
		managedPerkData.Description = constant26
		UnityEngine.Sprite icon = this.Icon
		managedPerkData.Icon = icon
		System.Int32 bonusValue2 = this.BonusValue
		managedPerkData.Value = bonusValue2
		System.Single lootValue2 = this.LootValue
		managedPerkData.LootValue = lootValue2
		managedPerkData.ID = hashCode
		System.String _Guid2 = this._Guid

		System.Int32 hashCode2 = _Guid2.GetHashCode()

		GameDataConversionUtilities.RegisterManagedPrefabData<ProjectM.ManagedPerkData>()
		System.String _Guid3 = this._Guid

		[instruction error - managed method being called is null]

		if (hashCode2 != 0)

		    [instruction error - managed method being called is null]
		else

		    ProjectM.AssetGuid assetGuid = ProjectM.AssetGuid.FromString()
		endif
        
		System.String _Guid4 = this._Guid

		System.Int32 hashCode3 = _Guid4.GetHashCode()

		System.String name2 = base.name

		GameDataConversionUtilities.RegisterPrefab()
		System.String _Guid5 = this._Guid

		System.Int32 hashCode4 = _Guid5.GetHashCode()

		System.Boolean boolean3 = .AddComponentData<ProjectM.PrefabGUID>()

		GameDataConversionUtilities.RegisterDataEvent<ProjectM.PerkData>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PerkDataAsset
	System.Void .ctor()

		base..ctor()
		return


