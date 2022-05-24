Type: ProjectM.Sequencer.SequenceGraphNode_GetBoneFromEntityAndType:
	Base Class: 
		ProjectM.Sequencer.SequenceGraphNode

	Interfaces:

	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.GraphFunction
		File Offset 0x000CA610
		Ram Offset 0x1800cb210
		Virtual Method Slot: 4

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CC54B0
		Ram Offset 0x184cc60b0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CC5570
		Ram Offset 0x184cc6170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector2
			Default Value: 
	Method: ValidSocketInTypes:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.BlackboardRegisterType[]
		File Offset 0x04CC5420
		Ram Offset 0x184cc6020
		Virtual Method Slot: 9

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: CalculateInSocketTypes:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x04CC51A0
		Ram Offset 0x184cc5da0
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
		File Offset 0x04CC5210
		Ram Offset 0x184cc5e10
		Virtual Method Slot: 12

		Parameter 0:
			Name: socketTypes
			Type: Stunlock.Sequencer.BlackboardRegisterType[]
			Default Value: 
		Parameter 1:
			Name: changedSockets
			Type: System.Collections.Generic.List`1<System.String>
			Default Value: 