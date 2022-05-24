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
		File Offset 0x00D123C0
		Ram Offset 0x180d135c0
		Virtual Method Slot: 4

	Method: get_DurationParameter:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x0365B8A0
		Ram Offset 0x18365caa0
		Virtual Method Slot: 65535

	Method: set_DurationParameter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365B9E0
		Ram Offset 0x18365cbe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_GraphData:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.SequenceGraphData
		File Offset 0x00C82570
		Ram Offset 0x180c83770
		Virtual Method Slot: 65535

	Method: get_HasGraphData:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0365B8C0
		Ram Offset 0x18365cac0
		Virtual Method Slot: 65535

	Method: get_InputMappings:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode_Graph/BlackboardGraphMapping>
		File Offset 0x00C82C00
		Ram Offset 0x180c83e00
		Virtual Method Slot: 65535

	Method: set_InputMappings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C82B20
		Ram Offset 0x180c83d20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode_Graph/BlackboardGraphMapping>
			Default Value: 
	Method: get_OutputMappings:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode_Graph/BlackboardGraphMapping>
		File Offset 0x00C82BF0
		Ram Offset 0x180c83df0
		Virtual Method Slot: 65535

	Method: set_OutputMappings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C82C50
		Ram Offset 0x180c83e50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode_Graph/BlackboardGraphMapping>
			Default Value: 
	Method: get_NodeCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0365B920
		Ram Offset 0x18365cb20
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 11

	Method: SetGraphReference:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C82DE0
		Ram Offset 0x180c83fe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: graphReference
			Type: ProjectM.Sequencer.SequenceGraphData
			Default Value: 
	Method: GetDuration:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0365B130
		Ram Offset 0x18365c330
		Virtual Method Slot: 8

	Method: GetNodeStatus:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.NodeStatus
		File Offset 0x0365B1D0
		Ram Offset 0x18365c3d0
		Virtual Method Slot: 10

	Method: OnVersionChanged:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0365B6F0
		Ram Offset 0x18365c8f0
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
		File Offset 0x0365B760
		Ram Offset 0x18365c960
		Virtual Method Slot: 65535
