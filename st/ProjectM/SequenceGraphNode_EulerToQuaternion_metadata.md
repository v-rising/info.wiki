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
		File Offset 0x00109520
		Ram Offset 0x18010a120
		Virtual Method Slot: 65535

	Method: set_AngleType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011282B0
		Ram Offset 0x181128eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.AngleType
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.GraphFunction
		File Offset 0x00CE82F0
		Ram Offset 0x180ce8ef0
		Virtual Method Slot: 4

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CC41A0
		Ram Offset 0x184cc4da0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CC4240
		Ram Offset 0x184cc4e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector2
			Default Value: 
	Method: ValidSocketInTypes:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.BlackboardRegisterType[]
		File Offset 0x04CC4140
		Ram Offset 0x184cc4d40
		Virtual Method Slot: 9

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: CalculateInSocketTypes:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x04CC3F00
		Ram Offset 0x184cc4b00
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
		File Offset 0x04CC3F70
		Ram Offset 0x184cc4b70
		Virtual Method Slot: 12

		Parameter 0:
			Name: socketTypes
			Type: Stunlock.Sequencer.BlackboardRegisterType[]
			Default Value: 
		Parameter 1:
			Name: changedSockets
			Type: System.Collections.Generic.List`1<System.String>
			Default Value: 