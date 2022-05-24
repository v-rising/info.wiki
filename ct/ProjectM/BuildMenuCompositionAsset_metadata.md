Type: ProjectM.UI.BuildMenuCompositionAsset:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:
		ProjectM.IConvertAsset

	Nested Types:
		ProjectM.UI.BuildMenuCompositionAsset/<>c

	Field: _Guid
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Categories
		Type: ProjectM.UI.BuildMenuCategoryAsset[]
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_PrefabGuid:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x01DFC470
		Ram Offset 0x181dfd670
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DFB9A0
		Ram Offset 0x181dfcba0
		Virtual Method Slot: 4

		Parameter 0:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: AddStructure:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01DFB390
		Ram Offset 0x181dfc590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: structure
			Type: UnityEngine.Object
			Default Value: 
		Parameter 1:
			Name: structureBlob
			Type: ProjectM.UI.BuildMenuStructureBlob
			Default Value: 
		Parameter 2:
			Name: blobBuilder
			Type: Unity.Entities.BlobBuilder
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01365130
		Ram Offset 0x181366330
		Virtual Method Slot: 65535
