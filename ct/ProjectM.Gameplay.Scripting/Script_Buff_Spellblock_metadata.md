Type: ProjectM.Gameplay.Scripting.Script_Buff_Spellblock:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_Buff_Spellblock/Server

	Field: SpellblockBuffType
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: TriggerBuffDuration
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: IgnoreSpellBlockFlags
		Type: ProjectM.AbilityTypeFlag
		Offset in Defining Type: 0x24
		Has Default: False

	Field: TriggerSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x28
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0250F910
		Ram Offset 0x182510b10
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
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0250F9D0
		Ram Offset 0x182510bd0
		Virtual Method Slot: 65535
