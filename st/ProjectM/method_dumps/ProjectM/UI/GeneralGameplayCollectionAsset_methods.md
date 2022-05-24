Type: GeneralGameplayCollectionAsset


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GeneralGameplayCollectionAsset
	System.Int32 get_GuidHash()
		System.String _Guid = this._Guid

		System.Object object = _Guid.Clone()
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GeneralGameplayCollectionAsset
	System.Void Convert(Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		Unity.Entities.Entity entity = conversionSystem.CreateAdditionalEntity(this) //(Object uobject)
		System.String _Guid = this._Guid

		System.Int32 hashCode = _Guid.GetHashCode()
		StunLocalization.LocalizationKey lKey_PerformanceInfoMessage = this.LKey_PerformanceInfoMessage

		System.Boolean boolean = .AddComponentData<ProjectM.PrefabGUID>()
		ulong local9 = 0

		System.Boolean boolean2 = .AddComponentData<Unity.Entities.Prefab>(entity, local9) //(Entity entity, T componentData)

		System.Boolean boolean3 = .AddComponentData<ProjectM.GeneralGameplayCollection>()

		System.String name = base.name

		System.String string = System.String.Concat("(GeneralGameplayCollection) ", name) //(String str0, String str1)

		ProjectM.AssetGuid assetGuid = ProjectM.AssetGuid.FromString()

		GameDataConversionUtilities.RegisterPrefab()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GeneralGameplayCollectionAsset
	ProjectM.PrefabGUID GetPrefabGUID()
		System.String _Guid = this._Guid

		System.Object object = _Guid.Clone()
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GeneralGameplayCollectionAsset
	System.Void .ctor()

		base..ctor()
		return


