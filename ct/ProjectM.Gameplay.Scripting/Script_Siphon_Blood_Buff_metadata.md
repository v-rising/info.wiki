Type: ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff/Server
		ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff/Client

	Field: HUD_ShowAbortText
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: HUD_IsRevive
		Type: System.Boolean
		Offset in Defining Type: 0x19
		Has Default: False

	Field: ImmaterialDuration
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: ImmaterialSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02513F00
		Ram Offset 0x182515100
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
		File Offset 0x02514010
		Ram Offset 0x182515210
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
