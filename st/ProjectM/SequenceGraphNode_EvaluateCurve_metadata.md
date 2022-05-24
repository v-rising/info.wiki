Type: ProjectM.Sequencer.SequenceGraphNode_EvaluateCurve:
	Base Class: 
		ProjectM.Sequencer.SequenceGraphNode

	Interfaces:

	Field: _Curve
		Type: ProjectM.CurveInstance
		Offset in Defining Type: 0x38
		Has Default: False

	Method: get_Curve:
		Accessibility: Public
		Return Type: ProjectM.CurveInstance
		File Offset 0x0077D9D0
		Ram Offset 0x18077e5d0
		Virtual Method Slot: 65535

	Method: set_Curve:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879910
		Ram Offset 0x18087a510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.CurveInstance
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.GraphFunction
		File Offset 0x00CEA8E0
		Ram Offset 0x180ceb4e0
		Virtual Method Slot: 4

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CC4600
		Ram Offset 0x184cc5200
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CC4560
		Ram Offset 0x184cc5160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector2
			Default Value: 
	Method: ValidSocketInTypes:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.BlackboardRegisterType[]
		File Offset 0x04CC4500
		Ram Offset 0x184cc5100
		Virtual Method Slot: 9

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: CalculateOutSocketTypes:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x04CC42E0
		Ram Offset 0x184cc4ee0
		Virtual Method Slot: 12

		Parameter 0:
			Name: socketTypes
			Type: Stunlock.Sequencer.BlackboardRegisterType[]
			Default Value: 
		Parameter 1:
			Name: changedSockets
			Type: System.Collections.Generic.List`1<System.String>
			Default Value: 