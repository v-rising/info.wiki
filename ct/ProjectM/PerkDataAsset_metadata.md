Type: ProjectM.PerkDataAsset:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:
		ProjectM.IConvertAsset

	Field: Name
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x18
		Has Default: False

	Field: DescriptionBuilder
		Type: ProjectM.UI.LocalizedStringBuilder
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Icon
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x30
		Has Default: False

	Field: BonusValue
		Type: System.Int32
		Offset in Defining Type: 0x38
		Has Default: False

	Field: LootValue
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: _Guid
		Type: System.String
		Offset in Defining Type: 0x40
		Has Default: False

	Method: get_GuidHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02ACDF30
		Ram Offset 0x182acf130
		Virtual Method Slot: 65535

	Method: GetPrefabGUID:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x02ACDF30
		Ram Offset 0x182acf130
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02ACDBE0
		Ram Offset 0x182acede0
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
