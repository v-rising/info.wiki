Type: MissionInjureDataAsset


	Generated Pseudocode:

	Declaring Type: ProjectM.MissionInjureDataAsset
	System.Int32 get_GuidHash()
		System.String _Guid = this._Guid

		System.Object object = _Guid.Clone()
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MissionInjureDataAsset
	ProjectM.PrefabGUID GetPrefabGUID()
		System.String _Guid = this._Guid

		System.Object object = _Guid.Clone()
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MissionInjureDataAsset
	System.Void Convert(Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		Unity.Entities.Entity entity = conversionSystem.CreateAdditionalEntity(this) //(Object uobject)

		System.Boolean boolean = .AddComponent<Unity.Entities.Prefab>(entity) //(Entity entity)
		ProjectM.ManagedMissionInjureDataAsset managedMissionInjureDataAsset = new ProjectM.ManagedMissionInjureDataAsset()

		managedMissionInjureDataAsset..ctor()
		StunLocalization.LocalizationKey name = this.Name
		managedMissionInjureDataAsset.Name = name
		StunLocalization.LocalizationKey description = this.Description
		managedMissionInjureDataAsset.Description = description
		UnityEngine.Sprite icon = this.Icon
		managedMissionInjureDataAsset.Icon = icon
		System.String _Guid = this._Guid

		System.Int32 hashCode = _Guid.GetHashCode()

		GameDataConversionUtilities.RegisterManagedPrefabData<ProjectM.ManagedMissionInjureDataAsset>()
		System.String _Guid2 = this._Guid

		[instruction error - managed method being called is null]

		if (hashCode != 0)

		    [instruction error - managed method being called is null]
		else

		    ProjectM.AssetGuid assetGuid = ProjectM.AssetGuid.FromString()
		endif
        
		System.String _Guid3 = this._Guid

		System.Int32 hashCode2 = _Guid3.GetHashCode()

		System.String name2 = base.name

		GameDataConversionUtilities.RegisterPrefab()
		System.String _Guid4 = this._Guid

		System.Int32 hashCode3 = _Guid4.GetHashCode()

		System.Boolean boolean2 = .AddComponentData<ProjectM.PrefabGUID>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MissionInjureDataAsset
	System.Void .ctor()

		base..ctor()
		return


