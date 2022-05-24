Type: ProjectM.DurabilityAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: DurabilityAssetSettings
		Type: ProjectM.Item_DurabilitySettings_Asset
		Offset in Defining Type: 0x18
		Has Default: False

	Field: OverrideDurabilityFromStatsAsset
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: OverrideMaxDurability
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: RepairSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x28
		Has Default: False

	Field: LoseDurabilityOnDamageTaken
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Field: TakeDamageDurabilityLossFactor
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Field: LoseDurabilityOnDamageDealt
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False

	Field: DealDamageTypeModifiers
		Type: ProjectM.Shared.DurabilityDamageModifiers
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: LoseDurabilityOnSpellUse
		Type: System.Boolean
		Offset in Defining Type: 0x48
		Has Default: False

	Field: Factor_One_WeaponLevelBelow
		Type: System.Single
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: Factor_Two_WeaponLevelsBelow
		Type: System.Single
		Offset in Defining Type: 0x50
		Has Default: False

	Field: Factor_Three_WeaponLevelsBelow
		Type: System.Single
		Offset in Defining Type: 0x54
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024F4D60
		Ram Offset 0x1824f5f60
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
		File Offset 0x024F52E0
		Ram Offset 0x1824f64e0
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024F5340
		Ram Offset 0x1824f6540
		Virtual Method Slot: 65535
