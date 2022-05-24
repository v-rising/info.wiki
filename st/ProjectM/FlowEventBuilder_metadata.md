Type: Stunlock.Sequencer.FlowEventBuilder:
	Base Class: 
		Stunlock.Sequencer.SequencerEventBuilder

	Interfaces:

	Field: FlowType
		Type: Stunlock.Sequencer.FlowTypeEnum
		Offset in Defining Type: 0x38
		Has Default: False

	Field: PlayMode
		Type: Stunlock.Sequencer.PlayModeEnum
		Offset in Defining Type: 0x39
		Has Default: False

	Field: SpeedMode
		Type: Stunlock.Sequencer.FlowNodeSpeedMode
		Offset in Defining Type: 0x3A
		Has Default: False

	Field: SpeedParameter
		Type: Stunlock.Sequencer.BlackboardParameterBuilder
		Offset in Defining Type: 0x40
		Has Default: False

	Field: RepeatsParameter
		Type: Stunlock.Sequencer.BlackboardParameterBuilder
		Offset in Defining Type: 0x58
		Has Default: False

	Field: ConditionsEvaluationMode
		Type: Stunlock.Sequencer.ConditionsEvaluationMode
		Offset in Defining Type: 0x70
		Has Default: False

	Field: Conditions
		Type: Stunlock.Sequencer.ConditionBuilder[]
		Offset in Defining Type: 0x78
		Has Default: False

	Field: ChildStartIndex
		Type: System.Int32
		Offset in Defining Type: 0x80
		Has Default: False

	Field: ChildCount
		Type: System.Int32
		Offset in Defining Type: 0x84
		Has Default: False

	Field: Speed
		Type: System.Single
		Offset in Defining Type: 0x88
		Has Default: False

	Field: Children
		Type: Stunlock.Sequencer.SequencerEventBuilder[]
		Offset in Defining Type: 0x90
		Has Default: False

	Method: ConvertNodeIndexes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F88B0
		Ram Offset 0x1848f94b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: events
			Type: System.Collections.Generic.List`1<Stunlock.Sequencer.SequencerEventBuilder>
			Default Value: 
	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F8A40
		Ram Offset 0x1848f9640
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
		File Offset 0x0061B9F0
		Ram Offset 0x18061c5f0
		Virtual Method Slot: 4

	Method: GetDebugName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x048F8BC0
		Ram Offset 0x1848f97c0
		Virtual Method Slot: 6

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F8C60
		Ram Offset 0x1848f9860
		Virtual Method Slot: 65535
