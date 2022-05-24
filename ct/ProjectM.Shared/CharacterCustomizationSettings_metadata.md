Type: ProjectM.CharacterCustomizationSettings:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:
		ProjectM.IConvertAsset

	Field: SkintoneColors
		Type: ProjectM.ColorCollection
		Offset in Defining Type: 0x18
		Has Default: False

	Field: EyeColors
		Type: ProjectM.ColorCollection
		Offset in Defining Type: 0x20
		Has Default: False

	Field: HairColors
		Type: ProjectM.ColorCollection
		Offset in Defining Type: 0x28
		Has Default: False

	Field: MaleFaces
		Type: ProjectM.FeaturesCollection
		Offset in Defining Type: 0x30
		Has Default: False

	Field: MaleHairs
		Type: ProjectM.FeaturesCollection
		Offset in Defining Type: 0x38
		Has Default: False

	Field: MaleFeatures
		Type: ProjectM.FeaturesCollection
		Offset in Defining Type: 0x40
		Has Default: False

	Field: MaleAccessories
		Type: ProjectM.FeaturesCollection
		Offset in Defining Type: 0x48
		Has Default: False

	Field: FemaleFaces
		Type: ProjectM.FeaturesCollection
		Offset in Defining Type: 0x50
		Has Default: False

	Field: FemaleHairs
		Type: ProjectM.FeaturesCollection
		Offset in Defining Type: 0x58
		Has Default: False

	Field: FemaleFeatures
		Type: ProjectM.FeaturesCollection
		Offset in Defining Type: 0x60
		Has Default: False

	Field: FemaleAccessories
		Type: ProjectM.FeaturesCollection
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _Guid
		Type: System.String
		Offset in Defining Type: 0x70
		Has Default: False

	Method: get_GuidHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x027BC150
		Ram Offset 0x1827bd350
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027BB8D0
		Ram Offset 0x1827bcad0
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
