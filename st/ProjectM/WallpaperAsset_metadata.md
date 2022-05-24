Type: WallpaperAsset:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:
		ProjectM.IConvertAsset

	Nested Types:
		WallpaperAsset/ReorderableArray_ObjectDatas
		WallpaperAsset/ObjectData
		WallpaperAsset/InstanceData

	Field: WallPrefabs
		Type: WallpaperAsset/ReorderableArray_ObjectDatas
		Offset in Defining Type: 0x18
		Has Default: False

	Field: PillarPrefabs
		Type: WallpaperAsset/ReorderableArray_ObjectDatas
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Instances
		Type: WallpaperAsset/InstanceData[]
		Offset in Defining Type: 0x28
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A6DAB0
		Ram Offset 0x184a6e6b0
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
		File Offset 0x007345B0
		Ram Offset 0x1807351b0
		Virtual Method Slot: 65535
