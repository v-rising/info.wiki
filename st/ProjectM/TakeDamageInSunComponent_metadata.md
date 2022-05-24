Type: ProjectM.TakeDamageInSunComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: DebuffPrefab
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: MaxSunShield
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: SunShieldRecoverySpeed
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: SunChargeUpTime
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: SunCooldownTime
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: SunChargeUpSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x30
		Has Default: False

	Field: SunChargeUpSunbeamSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x38
		Has Default: False

	Field: SunCooldownSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x40
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BBA980
		Ram Offset 0x184bbb580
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
		File Offset 0x04BBAB30
		Ram Offset 0x184bbb730
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BBAB90
		Ram Offset 0x184bbb790
		Virtual Method Slot: 65535
