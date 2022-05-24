Type: ProjectM.EquippableComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:

	Field: BuffComponent
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Model
		Type: ProjectM.Hybrid.HybridEquipmentComponent
		Offset in Defining Type: 0x20
		Has Default: False

	Field: FemaleModel
		Type: ProjectM.Hybrid.HybridEquipmentComponent
		Offset in Defining Type: 0x28
		Has Default: False

	Field: EquipmentSet
		Type: ProjectM.EquipmentSetAsset
		Offset in Defining Type: 0x30
		Has Default: False

	Field: EquipmentType
		Type: ProjectM.EquipmentType
		Offset in Defining Type: 0x38
		Has Default: False

	Field: WeaponType
		Type: ProjectM.WeaponType
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: SCTBrokenText
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x40
		Has Default: False

	Field: HideCharacterHairOnEquip
		Type: System.Boolean
		Offset in Defining Type: 0x50
		Has Default: False

	Field: HideCharacterFacialFeaturesOnEquip
		Type: System.Boolean
		Offset in Defining Type: 0x51
		Has Default: False

	Field: HideCharacterHeadOnEquip
		Type: System.Boolean
		Offset in Defining Type: 0x52
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048EE710
		Ram Offset 0x1848ef310
		Virtual Method Slot: 65535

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
	Method: GetRequiredNetworked:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048EEAB0
		Ram Offset 0x1848ef6b0
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072EE30
		Ram Offset 0x18072fa30
		Virtual Method Slot: 65535
