Type: ProjectM.Gameplay.Scripting.Script_Buff_Spellblock_DataServer:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: SpellblockBuffType
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x0
		Has Default: False

	Field: TriggerBuffDuration
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: IgnoreSpellBlockFlags
		Type: ProjectM.AbilityTypeFlag
		Offset in Defining Type: 0x8
		Has Default: False

	Field: TriggerSequence
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0xC
		Has Default: False
