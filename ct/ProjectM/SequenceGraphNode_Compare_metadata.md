Type: ProjectM.Sequencer.SequenceGraphNode_Compare:
	Base Class: 
		ProjectM.Sequencer.SequenceGraphNode

	Interfaces:

	Field: _CompareType
		Type: ProjectM.Sequencer.CompareType
		Offset in Defining Type: 0x38
		Has Default: False

	Method: get_CompareType:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.CompareType
		File Offset 0x00C944C0
		Ram Offset 0x180c956c0
		Virtual Method Slot: 65535

	Method: set_CompareType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C94920
		Ram Offset 0x180c95b20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.CompareType
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.GraphFunction
		File Offset 0x00DB4A90
		Ram Offset 0x180db5c90
		Virtual Method Slot: 4

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03666B60
		Ram Offset 0x183667d60
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03666C20
		Ram Offset 0x183667e20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector2
			Default Value: 
	Method: ValidSocketInTypes:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.BlackboardRegisterType[]
		File Offset 0x03666B00
		Ram Offset 0x183667d00
		Virtual Method Slot: 9

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: CalculateOutSocketTypes:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x03666930
		Ram Offset 0x183667b30
		Virtual Method Slot: 12

		Parameter 0:
			Name: socketTypes
			Type: Stunlock.Sequencer.BlackboardRegisterType[]
			Default Value: 
		Parameter 1:
			Name: changedSockets
			Type: System.Collections.Generic.List`1<System.String>
			Default Value: 