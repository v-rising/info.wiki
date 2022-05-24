Type: ProjectM.ManagedStationBonusData:
	Base Class: 
		System.Object

	Interfaces:
		Unity.Entities.IComponentData
		System.ICloneable

	Field: BonusType
		Type: ProjectM.StationBonusType
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Requirement
		Type: ProjectM.StationBonusRequirement
		Offset in Defining Type: 0x14
		Has Default: False

	Field: ModificationValue
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Icon_Unlocked
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Icon_Locked
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Icon_Bonus
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Icon_Unlocked_TextImage
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x38
		Has Default: False

	Field: Icon_Locked_TextImage
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x40
		Has Default: False

	Field: BonusKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x48
		Has Default: False

	Field: TextRequirements
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x58
		Has Default: False

	Field: TextBonus
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x68
		Has Default: False

	Method: System.ICloneable.Clone:
		Accessibility: Private
		Return Type: System.Object
		File Offset 0x00000400
		Ram Offset 0x180001000
		Virtual Method Slot: 4

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
