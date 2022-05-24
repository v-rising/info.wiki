Type: ProjectM.Gameplay.Scripting.Script_PlaySequenceWhenHasBuff:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_PlaySequenceWhenHasBuff/Client

	Field: BuffType
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: BuffSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02512920
		Ram Offset 0x182513b20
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
		File Offset 0x025129D0
		Ram Offset 0x182513bd0
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A60D10
		Ram Offset 0x181a61f10
		Virtual Method Slot: 65535
