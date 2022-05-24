Type: ProjectM.FactionAsset:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:
		ProjectM.IConvertAsset

	Field: Name
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Membership
		Type: ProjectM.FactionEnum
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Friendly
		Type: ProjectM.FactionEnum
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: Neutral
		Type: ProjectM.FactionEnum
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Hostile
		Type: ProjectM.FactionEnum
		Offset in Defining Type: 0x34
		Has Default: False

	Field: AggroMultipliers
		Type: ProjectM.AggroFactionMultiplier_Editor[]
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _Guid
		Type: System.String
		Offset in Defining Type: 0x40
		Has Default: False

	Method: get_PrefabGuid:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x04B15ED0
		Ram Offset 0x184b16ad0
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B15B30
		Ram Offset 0x184b16730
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
