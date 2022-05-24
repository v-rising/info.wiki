Type: ProjectM.Sequencer.SequenceGraphNode_EulerToQuaternion:
	Base Class: 
		ProjectM.Sequencer.SequenceGraphNode

	Interfaces:

	Field: _AngleType
		Type: ProjectM.Sequencer.AngleType
		Offset in Defining Type: 0x38
		Has Default: False

	Method: get_AngleType:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.AngleType
		File Offset 0x00C944C0
		Ram Offset 0x180c956c0
		Virtual Method Slot: 65535

	Method: set_AngleType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C94920
		Ram Offset 0x180c95b20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.AngleType
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.GraphFunction
		File Offset 0x00DB31D0
		Ram Offset 0x180db43d0
		Virtual Method Slot: 4

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03667B60
		Ram Offset 0x183668d60
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03667C00
		Ram Offset 0x183668e00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector2
			Default Value: 
	Method: ValidSocketInTypes:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.BlackboardRegisterType[]
		File Offset 0x03667B00
		Ram Offset 0x183668d00
		Virtual Method Slot: 9

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: CalculateInSocketTypes:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x036678C0
		Ram Offset 0x183668ac0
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
		File Offset 0x03667930
		Ram Offset 0x183668b30
		Virtual Method Slot: 12

		Parameter 0:
			Name: socketTypes
			Type: Stunlock.Sequencer.BlackboardRegisterType[]
			Default Value: 
		Parameter 1:
			Name: changedSockets
			Type: System.Collections.Generic.List`1<System.String>
			Default Value: 