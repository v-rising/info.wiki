Type: ProjectM.Script_BloodBuff_ChanceToResetCooldownOnSpellCast_Spell:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Script_BloodBuff_ChanceToResetCooldownOnSpellCast_Spell/Server

	Field: SCT
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Chance
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: TriggerSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x30
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0250C290
		Ram Offset 0x18250d490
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
		File Offset 0x0250C350
		Ram Offset 0x18250d550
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
