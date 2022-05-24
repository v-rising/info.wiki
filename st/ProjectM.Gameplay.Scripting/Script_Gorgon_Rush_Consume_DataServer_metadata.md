Type: ProjectM.Gameplay.Scripting.Script_Gorgon_Rush_Consume_DataServer:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: SpellDamageImpact
		Type: ProjectM.DealDamageParameters
		Offset in Defining Type: 0x0
		Has Default: False

	Field: SpellDamageArea
		Type: ProjectM.DealDamageParameters
		Offset in Defining Type: 0x70
		Has Default: False

	Field: Radius
		Type: System.Single
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: BuffType
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0xE4
		Has Default: False

	Field: ConsumeSequence
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0xE8
		Has Default: False
