Type: WeakAssetReferenceBase


	Generated Pseudocode:

	Declaring Type: ProjectM.WeakAssetReferenceBase
	System.Boolean get_IsReferenceSet()
		System.String assetGuid = this.AssetGuid

		System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(assetGuid) //(String value)
		System.Boolean local4 = isNullOrEmpty == False
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.WeakAssetReferenceBase
	ProjectM.PrefabGUID GetPrefabGUID()
		System.String assetGuid = this.AssetGuid

		ProjectM.PrefabGUID prefabGUID = ProjectM.PrefabGUID.FromGuidString(assetGuid) //(String assetGuid)
		return prefabGUID



	Generated Pseudocode:

	Declaring Type: ProjectM.WeakAssetReferenceBase
	ProjectM.AssetGuid GetAssetGuid()

		[instruction error - managed method being called is null]

		if ( != 0)

		    [instruction error - managed method being called is null]
		else

		    ProjectM.AssetGuid assetGuid = ProjectM.AssetGuid.FromString()
		endif
        
		this. = constant5
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.WeakAssetReferenceBase
	System.Void .ctor()

		base..ctor()
		return


