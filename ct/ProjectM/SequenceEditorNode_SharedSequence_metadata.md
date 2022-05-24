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
		File Offset 0x00C829B0
		Ram Offset 0x180c83bb0
		Virtual Method Slot: 65535

	Method: get_BlackboardMappings:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode_SharedSequence/BlackboardMapping>
		File Offset 0x00C71E50
		Ram Offset 0x180c73050
		Virtual Method Slot: 65535

	Method: set_BlackboardMappings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C829F0
		Ram Offset 0x180c83bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode_SharedSequence/BlackboardMapping>
			Default Value: 
	Method: get_ExtendedName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0365CCE0
		Ram Offset 0x18365dee0
		Virtual Method Slot: 5

	Method: get_IconClass:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0365CD70
		Ram Offset 0x18365df70
		Virtual Method Slot: 6

	Method: GetDuration:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x01AEC310
		Ram Offset 0x181aed510
		Virtual Method Slot: 8

	Method: GetNodeStatus:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.NodeStatus
		File Offset 0x0365C9F0
		Ram Offset 0x18365dbf0
		Virtual Method Slot: 10

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365CC30
		Ram Offset 0x18365de30
		Virtual Method Slot: 65535
