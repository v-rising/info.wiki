Type: ProjectM.Sequencer.SequenceGraphNode_AxisAngleToQuaternion:
	Base Class: 
		ProjectM.Sequencer.SequenceGraphNode

	Interfaces:

	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.GraphFunction
		File Offset 0x00DAF520
		Ram Offset 0x180db0720
		Virtual Method Slot: 4

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03665B40
		Ram Offset 0x183666d40
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03665C00
		Ram Offset 0x183666e00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector2
			Default Value: 
	Method: ValidSocketInTypes:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.BlackboardRegisterType[]
		File Offset 0x03665AB0
		Ram Offset 0x183666cb0
		Virtual Method Slot: 9

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: CalculateInSocketTypes:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x036657E0
		Ram Offset 0x1836669e0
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
		File Offset 0x03665850
		Ram Offset 0x183666a50
		Virtual Method Slot: 12

		Parameter 0:
			Name: socketTypes
			Type: Stunlock.Sequencer.BlackboardRegisterType[]
			Default Value: 
		Parameter 1:
			Name: changedSockets
			Type: System.Collections.Generic.List`1<System.String>
			Default Value: 
	Method: GetDefaultValueByType:
		Accessibility: Family
		Return Type: Stunlock.Sequencer.SocketDefaultValue
		File Offset 0x03665A20
		Ram Offset 0x183666c20
		Virtual Method Slot: 7

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: socketType
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 