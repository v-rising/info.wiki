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
		File Offset 0x00D123C0
		Ram Offset 0x180d135c0
		Virtual Method Slot: 4

	Method: get_TopbarClass:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0366B190
		Ram Offset 0x18366c390
		Virtual Method Slot: 6

	Method: get_ValueName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71E10
		Ram Offset 0x180c73010
		Virtual Method Slot: 65535

	Method: set_ValueName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C81BA0
		Ram Offset 0x180c82da0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ValueType:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.BlackboardRegisterType
		File Offset 0x00C945D0
		Ram Offset 0x180c957d0
		Virtual Method Slot: 65535

	Method: set_ValueType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0366B1C0
		Ram Offset 0x18366c3c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0366B0F0
		Ram Offset 0x18366c2f0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0366B050
		Ram Offset 0x18366c250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector2
			Default Value: 
	Method: ValidSocketInTypes:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.BlackboardRegisterType[]
		File Offset 0x0366B010
		Ram Offset 0x18366c210
		Virtual Method Slot: 9

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: UpdateOutSockets:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0366AEF0
		Ram Offset 0x18366c0f0
		Virtual Method Slot: 65535
