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
		File Offset 0x00109520
		Ram Offset 0x18010a120
		Virtual Method Slot: 65535

	Method: set_CompareType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011282B0
		Ram Offset 0x181128eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.CompareType
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.GraphFunction
		File Offset 0x00CEAC80
		Ram Offset 0x180ceb880
		Virtual Method Slot: 4

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CC31A0
		Ram Offset 0x184cc3da0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CC3260
		Ram Offset 0x184cc3e60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector2
			Default Value: 
	Method: ValidSocketInTypes:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.BlackboardRegisterType[]
		File Offset 0x04CC3140
		Ram Offset 0x184cc3d40
		Virtual Method Slot: 9

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: CalculateOutSocketTypes:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x04CC2F70
		Ram Offset 0x184cc3b70
		Virtual Method Slot: 12

		Parameter 0:
			Name: socketTypes
			Type: Stunlock.Sequencer.BlackboardRegisterType[]
			Default Value: 
		Parameter 1:
			Name: changedSockets
			Type: System.Collections.Generic.List`1<System.String>
			Default Value: 