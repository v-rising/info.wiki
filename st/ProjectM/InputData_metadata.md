Type: Stunlock.Sequencer.InputData:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: EventState
		Type: Stunlock.Sequencer.EventStruct*
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Blackboard
		Type: Stunlock.Sequencer.Blackboard
		Offset in Defining Type: 0x8
		Has Default: False

	Field: SequenceAsset
		Type: Stunlock.Sequencer.SequenceAsset
		Offset in Defining Type: 0x10
		Has Default: False

	Field: SequencerEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x18
		Has Default: False

	Field: CurrentTime
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: CurrentFrame
		Type: System.Int32
		Offset in Defining Type: 0x24
		Has Default: False

	Field: Hidden
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Field: HiddenInFly
		Type: System.Boolean
		Offset in Defining Type: 0x29
		Has Default: False
