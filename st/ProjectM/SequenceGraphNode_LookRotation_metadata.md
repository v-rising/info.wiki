Type: ProjectM.Sequencer.SequenceGraphNode_LookRotation:
	Base Class: 
		ProjectM.Sequencer.SequenceGraphNode

	Interfaces:

	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.GraphFunction
		File Offset 0x0023D8E0
		Ram Offset 0x18023e4e0
		Virtual Method Slot: 4

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CC9320
		Ram Offset 0x184cc9f20
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CC9260
		Ram Offset 0x184cc9e60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector2
			Default Value: 
	Method: ValidSocketInTypes:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.BlackboardRegisterType[]
		File Offset 0x04CC9200
		Ram Offset 0x184cc9e00
		Virtual Method Slot: 9

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: CalculateOutSocketTypes:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x04CC9020
		Ram Offset 0x184cc9c20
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
		File Offset 0x04CC9180
		Ram Offset 0x184cc9d80
		Virtual Method Slot: 7

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: socketType
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 