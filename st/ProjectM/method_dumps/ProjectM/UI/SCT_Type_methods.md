Type: SCT_Type


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SCT_Type
	System.Int32 get_GuidHash()
		System.String _Guid = this._Guid

		System.Object object = _Guid.Clone()
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SCT_Type
	System.Void Convert(Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		Unity.Entities.Entity entity = conversionSystem.CreateAdditionalEntity(this) //(Object uobject)
		System.String _Guid = this._Guid

		System.Int32 hashCode = _Guid.GetHashCode()

		System.Boolean boolean = .AddComponentData<ProjectM.PrefabGUID>()
		ulong local8 = 0

		System.Boolean boolean2 = .AddComponentData<Unity.Entities.Prefab>(entity, local8) //(Entity entity, T componentData)

		System.String name = base.name

		System.String string = System.String.Concat("(SCTType) ", name) //(String str0, String str1)
		ProjectM.UI.ManagedSCTTypeData managedSCTTypeData = new ProjectM.UI.ManagedSCTTypeData()

		managedSCTTypeData..ctor()
		managedSCTTypeData.Asset = this

		ProjectM.AssetGuid assetGuid = ProjectM.AssetGuid.FromString()

		GameDataConversionUtilities.RegisterPrefab()

		GameDataConversionUtilities.RegisterManagedPrefabData<ProjectM.UI.ManagedSCTTypeData>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SCT_Type
	System.Void CopyGUIDHash()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SCT_Type
	ProjectM.PrefabGUID GetPrefabGUID()
		System.String _Guid = this._Guid

		System.Object object = _Guid.Clone()
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SCT_Type
	System.Void .ctor()

		base..ctor()
		return


