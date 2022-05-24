Type: ProjectM.EquipmentSetAsset:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:
		ProjectM.IConvertAsset

	Nested Types:
		ProjectM.EquipmentSetAsset/EquipmentSetBuffs

	Field: ItemSetName
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ItemsInSet
		Type: System.Collections.Generic.List`1<ProjectM.PrefabGuidComponent>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Settings
		Type: ProjectM.EquipmentSetAsset/EquipmentSetBuffs
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _Guid
		Type: System.String
		Offset in Defining Type: 0x38
		Has Default: False

	Method: get_PrefabGuid:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x02507260
		Ram Offset 0x182508460
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02506CE0
		Ram Offset 0x182507ee0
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
