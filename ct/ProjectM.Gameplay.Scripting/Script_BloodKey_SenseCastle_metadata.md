Type: ProjectM.Gameplay.Scripting.Script_BloodKey_SenseCastle:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_BloodKey_SenseCastle/Server
		ProjectM.Gameplay.Scripting.Script_BloodKey_SenseCastle/Client

	Field: Sequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x18
		Has Default: False

	Field: BeamSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x20
		Has Default: False

	Field: TimeBetweenPulses
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ProjectileSpeed
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: SenseCastleKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x30
		Has Default: False

	Field: StopSequenceDistance
		Type: System.Single
		Offset in Defining Type: 0x40
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0250E6F0
		Ram Offset 0x18250f8f0
		Virtual Method Slot: 7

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
		File Offset 0x0250E890
		Ram Offset 0x18250fa90
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0250E910
		Ram Offset 0x18250fb10
		Virtual Method Slot: 65535
