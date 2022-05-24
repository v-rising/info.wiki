Type: ProjectM.Sequencer.SequenceGraphNode_SubGraph:
	Base Class: 
		ProjectM.Sequencer.SequenceGraphNode

	Interfaces:

	Nested Types:
		ProjectM.Sequencer.SequenceGraphNode_SubGraph/<>c

	Field: _GraphData
		Type: ProjectM.Sequencer.SequenceGraphData
		Offset in Defining Type: 0x38
		Has Default: False

	Method: get_GraphData:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.SequenceGraphData
		File Offset 0x00C71E10
		Ram Offset 0x180c73010
		Virtual Method Slot: 65535

	Method: set_GraphData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03670530
		Ram Offset 0x183671730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.SequenceGraphData
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.GraphFunction
		File Offset 0x00DB4E50
		Ram Offset 0x180db6050
		Virtual Method Slot: 4

	Method: get_TopbarClass:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03670500
		Ram Offset 0x183671700
		Virtual Method Slot: 6

	Method: get_DisplayName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03670460
		Ram Offset 0x183671660
		Virtual Method Slot: 5

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036703F0
		Ram Offset 0x1836715f0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03670380
		Ram Offset 0x183671580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector2
			Default Value: 
	Method: ValidSocketInTypes:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.BlackboardRegisterType[]
		File Offset 0x036702D0
		Ram Offset 0x1836714d0
		Virtual Method Slot: 9

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: CalculateInSocketTypes:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x0366FD90
		Ram Offset 0x183670f90
		Virtual Method Slot: 11

		Parameter 0:
			Name: newSocketType
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: changedSockets
			Type: System.Collections.Generic.List`1<System.String>
			Default Value: 
	Method: CalculateOutSocketTypes:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x0366FE00
		Ram Offset 0x183671000
		Virtual Method Slot: 12

		Parameter 0:
			Name: socketTypes
			Type: Stunlock.Sequencer.BlackboardRegisterType[]
			Default Value: 
		Parameter 1:
			Name: changedSockets
			Type: System.Collections.Generic.List`1<System.String>
			Default Value: 
	Method: GetOverriddenInSocketName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0366FFB0
		Ram Offset 0x1836711b0
		Virtual Method Slot: 13

		Parameter 0:
			Name: inSocket
			Type: ProjectM.Sequencer.GraphNodeInSocket
			Default Value: 
	Method: GetOverriddenOutSocketName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03670130
		Ram Offset 0x183671330
		Virtual Method Slot: 14

		Parameter 0:
			Name: outSocket
			Type: ProjectM.Sequencer.GraphNodeOutSocket
			Default Value: 