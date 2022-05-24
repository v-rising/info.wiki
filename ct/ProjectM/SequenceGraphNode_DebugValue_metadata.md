Type: ProjectM.Sequencer.SequenceGraphNode_DebugValue:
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
		File Offset 0x00CA7920
		Ram Offset 0x180ca8b20
		Virtual Method Slot: 4

	Method: get_TopbarClass:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x036671E0
		Ram Offset 0x1836683e0
		Virtual Method Slot: 6

	Method: CalculateOutSocketTypes:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x03666CE0
		Ram Offset 0x183667ee0
		Virtual Method Slot: 12

		Parameter 0:
			Name: socketTypes
			Type: Stunlock.Sequencer.BlackboardRegisterType[]
			Default Value: 
		Parameter 1:
			Name: changedSockets
			Type: System.Collections.Generic.List`1<System.String>
			Default Value: 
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
		File Offset 0x03667210
		Ram Offset 0x183668410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 
	Method: UpdateInSockets:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03666EC0
		Ram Offset 0x1836680c0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03667110
		Ram Offset 0x183668310
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03667040
		Ram Offset 0x183668240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector2
			Default Value: 
	Method: ValidSocketInTypes:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.BlackboardRegisterType[]
		File Offset 0x03666FE0
		Ram Offset 0x1836681e0
		Virtual Method Slot: 9

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: HasInput:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03666D20
		Ram Offset 0x183667f20
		Virtual Method Slot: 65535
