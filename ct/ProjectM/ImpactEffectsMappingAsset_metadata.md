Type: ProjectM.ImpactEffectsMappingAsset:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:
		ProjectM.IConvertAsset

	Nested Types:
		ProjectM.ImpactEffectsMappingAsset/ImpactMaterialDataArray

	Field: ImpactMaterials
		Type: ProjectM.ImpactEffectsMappingAsset/ImpactMaterialDataArray
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _Guid
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_PrefabGUID:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x024432A0
		Ram Offset 0x1824444a0
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0295ECB0
		Ram Offset 0x18295feb0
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
