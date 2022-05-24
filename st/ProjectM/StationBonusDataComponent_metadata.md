Type: ProjectM.StationBonusDataComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: BonusType
		Type: ProjectM.StationBonusType
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Requirement
		Type: ProjectM.StationBonusRequirement
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: ModificationValue
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Icon_Unlocked
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Icon_Locked
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Icon_Bonus
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x38
		Has Default: False

	Field: Icon_Unlocked_TextImage
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x40
		Has Default: False

	Field: Icon_Locked_TextImage
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x48
		Has Default: False

	Field: BonusKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x50
		Has Default: False

	Field: TextRequirements
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x60
		Has Default: False

	Field: TextBonus
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x70
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B9CE60
		Ram Offset 0x184b9da60
		Virtual Method Slot: 4

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D5830
		Ram Offset 0x1805d6430
		Virtual Method Slot: 65535
