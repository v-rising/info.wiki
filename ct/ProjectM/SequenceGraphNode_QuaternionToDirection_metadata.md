Type: ProjectM.Sequencer.SequenceGraphNode_QuaternionToDirection:
	Base Class: 
		ProjectM.Sequencer.SequenceGraphNode

	Interfaces:

	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.GraphFunction
		File Offset 0x00DB3EE0
		Ram Offset 0x180db50e0
		Virtual Method Slot: 4

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0366E970
		Ram Offset 0x18366fb70
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0366EA10
		Ram Offset 0x18366fc10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector2
			Default Value: 
	Method: ValidSocketInTypes:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.BlackboardRegisterType[]
		File Offset 0x0366E910
		Ram Offset 0x18366fb10
		Virtual Method Slot: 9

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: CalculateInSocketTypes:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x0366E6D0
		Ram Offset 0x18366f8d0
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
		File Offset 0x0366E740
		Ram Offset 0x18366f940
		Virtual Method Slot: 12

		Parameter 0:
			Name: socketTypes
			Type: Stunlock.Sequencer.BlackboardRegisterType[]
			Default Value: 
		Parameter 1:
			Name: changedSockets
			Type: System.Collections.Generic.List`1<System.String>
			Default Value: 