Type: BuildMenuGroupAsset


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuGroupAsset
	System.Int32 get_GuidHash()
		System.String _Guid = this._Guid

		System.Object object = _Guid.Clone()
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuGroupAsset
	ProjectM.PrefabGUID GetPrefabGUID()
		System.String _Guid = this._Guid

		System.Object object = _Guid.Clone()
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuGroupAsset
	ProjectM.PrefabGUID get_PrefabGuid()
		System.String _Guid = this._Guid

		ProjectM.PrefabGUID prefabGUID = ProjectM.PrefabGUID.FromGuidString(_Guid) //(String assetGuid)
		return prefabGUID



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuGroupAsset
	System.Void Convert(Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.UI.ManagedBuildMenuGroupData managedBuildMenuGroupData = new ProjectM.UI.ManagedBuildMenuGroupData()

		managedBuildMenuGroupData..ctor()
		StunLocalization.LocalizationKey name = this.Name
		managedBuildMenuGroupData.Name = name
		StunLocalization.LocalizationKey description = this.Description
		managedBuildMenuGroupData.Description = description
		UnityEngine.Sprite icon = this.Icon
		managedBuildMenuGroupData.Icon = icon
		System.String _Guid = this._Guid

		ProjectM.PrefabGUID prefabGUID = ProjectM.PrefabGUID.FromGuidString(_Guid) //(String assetGuid)
		System.Int32 local11 = prefabGUID.GuidHash

		GameDataConversionUtilities.RegisterManagedPrefabData<ProjectM.UI.ManagedBuildMenuGroupData>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuGroupAsset
	System.Void .ctor()

		base..ctor()
		return


