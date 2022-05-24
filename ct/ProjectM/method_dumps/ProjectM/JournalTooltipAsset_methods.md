Type: JournalTooltipAsset


	Generated Pseudocode:

	Declaring Type: ProjectM.JournalTooltipAsset
	System.Int32 get_GuidHash()
		System.String _Guid = this._Guid

		System.Object object = _Guid.Clone()
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.JournalTooltipAsset
	ProjectM.PrefabGUID GetPrefabGUID()
		System.String _Guid = this._Guid

		System.Object object = _Guid.Clone()
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.JournalTooltipAsset
	System.Void Convert(Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.String _Guid = this._Guid

		System.Int32 hashCode = _Guid.GetHashCode()

		Unity.Entities.Entity entity = conversionSystem.CreateAdditionalEntity(this) //(Object uobject)

		System.Boolean boolean = .AddComponentData<ProjectM.PrefabGUID>()

		System.Boolean boolean2 = .AddComponent<Unity.Entities.Prefab>(entity) //(Entity entity)

		System.Boolean boolean3 = .AddComponentData<ProjectM.JournalTooltip>()
		System.String _Guid2 = this._Guid

		[instruction error - managed method being called is null]

		if (boolean3 != False)

		    [instruction error - managed method being called is null]
		else

		    ProjectM.AssetGuid assetGuid = ProjectM.AssetGuid.FromString()
		endif
        
		System.String _Guid3 = this._Guid

		System.Int32 hashCode2 = _Guid3.GetHashCode()

		System.String name = base.name

		GameDataConversionUtilities.RegisterPrefab()
		ProjectM.ManagedJournalTooltip managedJournalTooltip = new ProjectM.ManagedJournalTooltip()

		managedJournalTooltip..ctor()
		StunLocalization.LocalizationKey text = this.Text
		managedJournalTooltip.TextKey = text
		UnityEngine.Sprite icon = this.Icon
		managedJournalTooltip.Sprite = icon
		System.Int32 sortOrder = this.SortOrder
		managedJournalTooltip.SortOrder = sortOrder

		GameDataConversionUtilities.RegisterManagedPrefabData<ProjectM.ManagedJournalTooltip>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.JournalTooltipAsset
	System.Void .ctor()

		base..ctor()
		return


