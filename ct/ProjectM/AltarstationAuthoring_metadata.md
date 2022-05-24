Type: ProjectM.AltarstationAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Nested Types:
		ProjectM.AltarstationAuthoring/AltarRequirement
		ProjectM.AltarstationAuthoring/StationBonusArray

	Field: Bonuses
		Type: ProjectM.AltarstationAuthoring/StationBonusArray
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Requirements
		Type: ProjectM.AltarstationAuthoring/AltarRequirement[]
		Offset in Defining Type: 0x20
		Has Default: False

	Field: AbilityGuidPrefab
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Description
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x30
		Has Default: False

	Field: BackgroundImage
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x40
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022C61E0
		Ram Offset 0x1822c73e0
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
		File Offset 0x022C68A0
		Ram Offset 0x1822c7aa0
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CB0660
		Ram Offset 0x181cb1860
		Virtual Method Slot: 65535
