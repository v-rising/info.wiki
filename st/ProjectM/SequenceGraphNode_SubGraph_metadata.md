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
		File Offset 0x0077D9D0
		Ram Offset 0x18077e5d0
		Virtual Method Slot: 65535

	Method: set_GraphData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CCCB70
		Ram Offset 0x184ccd770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.SequenceGraphData
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.GraphFunction
		File Offset 0x000CA620
		Ram Offset 0x1800cb220
		Virtual Method Slot: 4

	Method: get_TopbarClass:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CCCB40
		Ram Offset 0x184ccd740
		Virtual Method Slot: 6

	Method: get_DisplayName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CCCAA0
		Ram Offset 0x184ccd6a0
		Virtual Method Slot: 5

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CCCA30
		Ram Offset 0x184ccd630
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CCC9C0
		Ram Offset 0x184ccd5c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector2
			Default Value: 
	Method: ValidSocketInTypes:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.BlackboardRegisterType[]
		File Offset 0x04CCC910
		Ram Offset 0x184ccd510
		Virtual Method Slot: 9

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: CalculateInSocketTypes:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x04CCC3D0
		Ram Offset 0x184cccfd0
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
		File Offset 0x04CCC440
		Ram Offset 0x184ccd040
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
		File Offset 0x04CCC5F0
		Ram Offset 0x184ccd1f0
		Virtual Method Slot: 13

		Parameter 0:
			Name: inSocket
			Type: ProjectM.Sequencer.GraphNodeInSocket
			Default Value: 
	Method: GetOverriddenOutSocketName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CCC770
		Ram Offset 0x184ccd370
		Virtual Method Slot: 14

		Parameter 0:
			Name: outSocket
			Type: ProjectM.Sequencer.GraphNodeOutSocket
			Default Value: 