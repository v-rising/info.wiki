Type: ProjectM.Sequencer.SpawnSequenceForEntity:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: SequenceGuid
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Target
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x4
		Has Default: False

	Field: SecondaryTarget
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x10
		Has Default: False

	Field: PlayOnSelf
		Type: System.Boolean
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: Scale
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: SequenceInstance
		Type: ProjectM.SequenceState
		Offset in Defining Type: 0x24
		Has Default: False

	Field: HandledPotentialError
		Type: System.Boolean
		Offset in Defining Type: 0x2C
		Has Default: False
