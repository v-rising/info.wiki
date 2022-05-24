Type: Stunlock.Sequencer.GraphEventBuilder:
	Base Class: 
		Stunlock.Sequencer.SequencerEventBuilder

	Interfaces:

	Static Field: GRAPH_END_PROGRAM
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2147483647

	Field: GraphBuilder
		Type: Stunlock.Sequencer.GraphBuilder
		Offset in Defining Type: 0x38
		Has Default: False

	Field: PlaybackType
		Type: Stunlock.Sequencer.GraphPlaybackType
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _DurationParameterGuid
		Type: System.String
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _TimeParameterGuid
		Type: System.String
		Offset in Defining Type: 0x50
		Has Default: False

	Field: GraphDurationIndex
		Type: System.Int32
		Offset in Defining Type: 0x58
		Has Default: False

	Field: GraphTimeIndex
		Type: System.Int32
		Offset in Defining Type: 0x5C
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9A8F0
		Ram Offset 0x181f9baf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: durationBlackboardGuid
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: timeBlackboardGuid
			Type: System.String
			Default Value: 
	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9A820
		Ram Offset 0x181f9ba20
		Virtual Method Slot: 5

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
		Parameter 3:
			Name: sequenceEditorObject
			Type: ProjectM.Sequencer.SequenceEditorObject
			Default Value: 
	Method: GetNodeType:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.NodeTypeEnum
		File Offset 0x00DAF960
		Ram Offset 0x180db0b60
		Virtual Method Slot: 4

	Method: GetDebugName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01F9A880
		Ram Offset 0x181f9ba80
		Virtual Method Slot: 6
