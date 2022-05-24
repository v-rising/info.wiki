Type: ProjectM.AbilityGroupComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Nested Types:
		ProjectM.AbilityGroupComponent/AbilitiesArray
		ProjectM.AbilityGroupComponent/WeakAbilitiesArray

	Field: AbilityCastConditions
		Type: System.Collections.Generic.List`1<ProjectM.AbilityCastCondition_Editor>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Name
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Description
		Type: ProjectM.UI.LocalizedStringBuilder
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Icon
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x38
		Has Default: False

	Field: AbilitySlots
		Type: ProjectM.AbilityGroupComponent/AbilitiesArray
		Offset in Defining Type: 0x40
		Has Default: False

	Field: AbilitySlotPrefabs
		Type: ProjectM.AbilityGroupComponent/WeakAbilitiesArray
		Offset in Defining Type: 0x48
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FAC130
		Ram Offset 0x180facd30
		Virtual Method Slot: 6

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
		File Offset 0x00FAC180
		Ram Offset 0x180facd80
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FAC260
		Ram Offset 0x180face60
		Virtual Method Slot: 65535
