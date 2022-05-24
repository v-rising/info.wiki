Type: ProgressionTree


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ProgressionTree
	System.Int32 get_GuidHash()
		System.String _Guid = this._Guid

		System.Object object = _Guid.Clone()
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ProgressionTree
	System.Void Convert(Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		Unity.Entities.Entity entity = conversionSystem.CreateAdditionalEntity(this) //(Object uobject)
		System.String _Guid = this._Guid

		System.Int32 hashCode = _Guid.GetHashCode()

		System.Boolean boolean = .AddComponentData<ProjectM.PrefabGUID>()
		ulong local8 = 0

		System.Boolean boolean2 = .AddComponentData<Unity.Entities.Prefab>(entity, local8) //(Entity entity, T componentData)

		.AddComponentObject(entity, this) //(Entity entity, Object componentData)

		System.String name = base.name

		System.String string = System.String.Concat("(ProgressionTree) ", name) //(String str0, String str1)

		ProjectM.AssetGuid assetGuid = ProjectM.AssetGuid.FromString()

		GameDataConversionUtilities.RegisterPrefab()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ProgressionTree
	System.Void CopyGUIDHash()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ProgressionTree
	ProjectM.PrefabGUID GetPrefabGUID()
		System.String _Guid = this._Guid

		System.Object object = _Guid.Clone()
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ProgressionTree
	System.Void .ctor()

		base..ctor()
		return


