Type: ProjectM.Sequencer.SequenceEditorNode_SharedSequence:
	Base Class: 
		ProjectM.Sequencer.SequenceEditorNode

	Interfaces:

	Nested Types:
		ProjectM.Sequencer.SequenceEditorNode_SharedSequence/BlackboardMapping

	Field: _SharedSequence
		Type: ProjectM.Sequencer.SequenceEditorObject
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _BlackboardMappings
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode_SharedSequence/BlackboardMapping>
		Offset in Defining Type: 0x70
		Has Default: False

	Method: get_SharedSequence:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.SequenceEditorObject
		File Offset 0x0087E8A0
		Ram Offset 0x18087f4a0
		Virtual Method Slot: 65535

	Method: get_BlackboardMappings:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode_SharedSequence/BlackboardMapping>
		File Offset 0x007E8010
		Ram Offset 0x1807e8c10
		Virtual Method Slot: 65535

	Method: set_BlackboardMappings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x014E88B0
		Ram Offset 0x1814e94b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode_SharedSequence/BlackboardMapping>
			Default Value: 
	Method: get_ExtendedName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CB9320
		Ram Offset 0x184cb9f20
		Virtual Method Slot: 5

	Method: get_IconClass:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CB93B0
		Ram Offset 0x184cb9fb0
		Virtual Method Slot: 6

	Method: GetDuration:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0061CB90
		Ram Offset 0x18061d790
		Virtual Method Slot: 8

	Method: GetNodeStatus:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.NodeStatus
		File Offset 0x04CB9030
		Ram Offset 0x184cb9c30
		Virtual Method Slot: 10

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB9270
		Ram Offset 0x184cb9e70
		Virtual Method Slot: 65535
