Type: ReferencedAssetDependency


	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetDependency
	static ProjectM.ReferencedAssetDependency CreatePrefab(UnityEngine.Object sourceObject, UnityEngine.GameObject dependsOnPrefab, ProjectM.AssetReferenceType referenceType, ProjectM.ConvertToEntityTarget convertToEntity)
		ulong local4 = 0
		sourceObject. = local4
		System.Int32 local5 = convertToEntity.value__
		sourceObject.m_CachedPtr = local4
		sourceObject. = local4
		sourceObject. = dependsOnPrefab
		sourceObject.m_CachedPtr = referenceType
		sourceObject. = 0
		sourceObject. = local5
		return sourceObject



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetDependency
	static ProjectM.ReferencedAssetDependency CreateAsset(UnityEngine.Object sourceObject, UnityEngine.Object dependsOnAsset, ProjectM.AssetReferenceType referenceType, ProjectM.ConvertToEntityTarget convertToEntity)
		ulong local4 = 0
		sourceObject. = local4
		System.Int32 local5 = convertToEntity.value__
		sourceObject.m_CachedPtr = local4
		sourceObject. = local4
		sourceObject. = dependsOnAsset
		sourceObject.m_CachedPtr = referenceType
		sourceObject. = 0
		sourceObject. = local5
		return sourceObject



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetDependency
	System.Void .ctor(UnityEngine.Object sourceObject, UnityEngine.Object dependsOn, System.Boolean isDependingOnPrefab, ProjectM.AssetReferenceType referenceType, ProjectM.ConvertToEntityTarget convertToEntity)
		this.SourceObject = sourceObject
		this.DependsOn = dependsOn
		this.ReferenceType = 0
		this.ConvertToEntity = 0
		this.IsDependingOnPrefab = isDependingOnPrefab
		return


