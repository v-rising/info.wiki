Type: ProjectM.UI.DangerTextParent:
	Base Class: 
		StunShared.UI.StunGUIBehaviour

	Interfaces:

	Field: Motion2DInOut
		Type: StunShared.UI.Motion2DInOut
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Prefab_NoBlood
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Prefab_HolyArea
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x38
		Has Default: False

	Field: Prefab_HeavyHolyArea
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x40
		Has Default: False

	Field: Prefab_Silver
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x48
		Has Default: False

	Field: Prefab_GarlicArea
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x50
		Has Default: False

	Field: DangerText
		Type: LocalizedText
		Offset in Defining Type: 0x58
		Has Default: False

	Field: LKey_SunDamage
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x60
		Has Default: False

	Field: LKey_NoBlood
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x70
		Has Default: False

	Field: LKey_HolyDamage
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x80
		Has Default: False

	Field: LKey_HeavyHolyDamage
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x90
		Has Default: False

	Field: LKey_GarlicExposure
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: LKey_Silver
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: _EntityManager
		Type: Unity.Entities.EntityManager
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: CurrentDangerTextType
		Type: ProjectM.UI.DangerTextType
		Offset in Defining Type: 0xD0
		Has Default: False

	Method: Initialize:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01421030
		Ram Offset 0x181421c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: prefabCollectionSystem
			Type: ProjectM.PrefabCollectionSystem
			Default Value: 
		Parameter 2:
			Name: hybridEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01421160
		Ram Offset 0x181421d60
		Virtual Method Slot: 65535

	Method: ShowDangerText:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01421090
		Ram Offset 0x181421c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dangerTextType
			Type: ProjectM.UI.DangerTextType
			Default Value: 
	Method: Hide:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01421020
		Ram Offset 0x181421c20
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072EE30
		Ram Offset 0x18072fa30
		Virtual Method Slot: 65535
