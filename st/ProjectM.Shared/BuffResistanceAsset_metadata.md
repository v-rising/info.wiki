Type: ProjectM.BuffResistanceAsset:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:
		ProjectM.IConvertAsset

	Nested Types:
		ProjectM.BuffResistanceAsset/BuffResistanceArray

	Field: Resistances
		Type: ProjectM.BuffResistanceAsset/BuffResistanceArray
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _Guid
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FB5F30
		Ram Offset 0x180fb6b30
		Virtual Method Slot: 4

		Parameter 0:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: get_PrefabGuid:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x00FB6350
		Ram Offset 0x180fb6f50
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x007345B0
		Ram Offset 0x1807351b0
		Virtual Method Slot: 65535
