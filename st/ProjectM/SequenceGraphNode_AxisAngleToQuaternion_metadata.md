Type: ProjectM.Sequencer.SequenceGraphNode_AxisAngleToQuaternion:
	Base Class: 
		ProjectM.Sequencer.SequenceGraphNode

	Interfaces:

	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.GraphFunction
		File Offset 0x00CE84C0
		Ram Offset 0x180ce90c0
		Virtual Method Slot: 4

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CC2180
		Ram Offset 0x184cc2d80
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CC2240
		Ram Offset 0x184cc2e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector2
			Default Value: 
	Method: ValidSocketInTypes:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.BlackboardRegisterType[]
		File Offset 0x04CC20F0
		Ram Offset 0x184cc2cf0
		Virtual Method Slot: 9

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: CalculateInSocketTypes:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x04CC1E20
		Ram Offset 0x184cc2a20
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
		File Offset 0x04CC1E90
		Ram Offset 0x184cc2a90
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
		File Offset 0x04CC2060
		Ram Offset 0x184cc2c60
		Virtual Method Slot: 7

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: socketType
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 