Type: SimpleAlternateMeshesGeneratorAsset:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:
		ProjectM.IConvertAsset

	Field: TargetPrefabs
		Type: ProjectM.WeakAssetReference`1<UnityEngine.GameObject>[]
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Instances
		Type: ProjectM.WeakAssetReference`1<ProjectM.WallpaperSetAuthoring>[]
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E24B90
		Ram Offset 0x181e25d90
		Virtual Method Slot: 4

		Parameter 0:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01365130
		Ram Offset 0x181366330
		Virtual Method Slot: 65535
