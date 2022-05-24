Type: ProjectM.Gameplay.Scripting.Script_RingAoE:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_RingAoE/Server
		ProjectM.Gameplay.Scripting.Script_RingAoE/Client

	Field: RingSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x18
		Has Default: False

	Field: GameplayEventId
		Type: ProjectM.GameplayEventId_Editor
		Offset in Defining Type: 0x20
		Has Default: False

	Field: HitFilter
		Type: ProjectM.Scripting.HitFilter
		Offset in Defining Type: 0x30
		Has Default: False

	Field: StartRadius
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Field: EndRadius
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: Duration
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: RingThickness
		Type: System.Single
		Offset in Defining Type: 0x40
		Has Default: False

	Field: TimeBetweenHits
		Type: System.Single
		Offset in Defining Type: 0x44
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D42B70
		Ram Offset 0x180d43770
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
		File Offset 0x00D42CC0
		Ram Offset 0x180d438c0
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D8820
		Ram Offset 0x1805d9420
		Virtual Method Slot: 65535
