Type: ProjectM.UI.BuildMenuGroupAsset:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:
		ProjectM.IConvertAsset

	Field: _Guid
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Name
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Description
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Icon
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x40
		Has Default: False

	Field: Blueprints
		Type: ProjectM.BlueprintDataComponent[]
		Offset in Defining Type: 0x48
		Has Default: False

	Method: get_GuidHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00FE1DF0
		Ram Offset 0x180fe29f0
		Virtual Method Slot: 65535

	Method: GetPrefabGUID:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x00FE1DF0
		Ram Offset 0x180fe29f0
		Virtual Method Slot: 65535

	Method: get_PrefabGuid:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x00FEAEF0
		Ram Offset 0x180febaf0
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047BFCF0
		Ram Offset 0x1847c08f0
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
