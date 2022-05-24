Type: ProjectM.Sequencer.SequenceEditorNode_Graph:
	Base Class: 
		ProjectM.Sequencer.SequenceEditorNode

	Interfaces:

	Nested Types:
		ProjectM.Sequencer.SequenceEditorNode_Graph/BlackboardGraphMapping

	Field: _DurationParameter
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _Duration
		Type: System.Single
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _GraphData
		Type: ProjectM.Sequencer.SequenceGraphData
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _InputMappings
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode_Graph/BlackboardGraphMapping>
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _OutputMappings
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode_Graph/BlackboardGraphMapping>
		Offset in Defining Type: 0x98
		Has Default: False

	Method: get_CurrentVersion:
		Accessibility: Family
		Return Type: System.Int32
		File Offset 0x000CA6D0
		Ram Offset 0x1800cb2d0
		Virtual Method Slot: 4

	Method: get_DurationParameter:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB7FC0
		Ram Offset 0x184cb8bc0
		Virtual Method Slot: 65535

	Method: set_DurationParameter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB8100
		Ram Offset 0x184cb8d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_GraphData:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.SequenceGraphData
		File Offset 0x005DC520
		Ram Offset 0x1805dd120
		Virtual Method Slot: 65535

	Method: get_HasGraphData:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04CB7FE0
		Ram Offset 0x184cb8be0
		Virtual Method Slot: 65535

	Method: get_InputMappings:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode_Graph/BlackboardGraphMapping>
		File Offset 0x00ED6CB0
		Ram Offset 0x180ed78b0
		Virtual Method Slot: 65535

	Method: set_InputMappings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CCF5C0
		Ram Offset 0x180cd01c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode_Graph/BlackboardGraphMapping>
			Default Value: 
	Method: get_OutputMappings:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode_Graph/BlackboardGraphMapping>
		File Offset 0x00D9C6B0
		Ram Offset 0x180d9d2b0
		Virtual Method Slot: 65535

	Method: set_OutputMappings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x018E0790
		Ram Offset 0x1818e1390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode_Graph/BlackboardGraphMapping>
			Default Value: 
	Method: get_NodeCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04CB8040
		Ram Offset 0x184cb8c40
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 11

	Method: SetGraphReference:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00ED6CC0
		Ram Offset 0x180ed78c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: graphReference
			Type: ProjectM.Sequencer.SequenceGraphData
			Default Value: 
	Method: GetDuration:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x04CB7850
		Ram Offset 0x184cb8450
		Virtual Method Slot: 8

	Method: GetNodeStatus:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.NodeStatus
		File Offset 0x04CB78F0
		Ram Offset 0x184cb84f0
		Virtual Method Slot: 10

	Method: OnVersionChanged:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04CB7E10
		Ram Offset 0x184cb8a10
		Virtual Method Slot: 12

		Parameter 0:
			Name: previousVersion
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: newVersion
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB7E80
		Ram Offset 0x184cb8a80
		Virtual Method Slot: 65535
