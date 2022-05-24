Type: ProjectM.Sequencer.SequenceGraphNode_InValue:
	Base Class: 
		ProjectM.Sequencer.SequenceGraphNode

	Interfaces:

	Field: _ValueName
		Type: System.String
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _ValueType
		Type: Stunlock.Sequencer.BlackboardRegisterType
		Offset in Defining Type: 0x40
		Has Default: False

	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.GraphFunction
		File Offset 0x000CA6D0
		Ram Offset 0x1800cb2d0
		Virtual Method Slot: 4

	Method: get_TopbarClass:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CC77D0
		Ram Offset 0x184cc83d0
		Virtual Method Slot: 6

	Method: get_ValueName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0077D9D0
		Ram Offset 0x18077e5d0
		Virtual Method Slot: 65535

	Method: set_ValueName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879910
		Ram Offset 0x18087a510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ValueType:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.BlackboardRegisterType
		File Offset 0x01A00D40
		Ram Offset 0x181a01940
		Virtual Method Slot: 65535

	Method: set_ValueType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CC7800
		Ram Offset 0x184cc8400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CC7730
		Ram Offset 0x184cc8330
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CC7690
		Ram Offset 0x184cc8290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector2
			Default Value: 
	Method: ValidSocketInTypes:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.BlackboardRegisterType[]
		File Offset 0x04CC7650
		Ram Offset 0x184cc8250
		Virtual Method Slot: 9

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: UpdateOutSockets:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04CC7530
		Ram Offset 0x184cc8130
		Virtual Method Slot: 65535
