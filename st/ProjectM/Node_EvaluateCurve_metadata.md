Type: ProjectM.Sequencer.Node_EvaluateCurve:
	Base Class: 
		Stunlock.Sequencer.GraphNodeBase

	Interfaces:

	Field: _InputName
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _Output
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _CurveGuid
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04D12CE0
		Ram Offset 0x184d138e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: input
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: output
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: curveGuid
			Type: System.Int32
			Default Value: 
	Method: IsNodeValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04D12C80
		Ram Offset 0x184d13880
		Virtual Method Slot: 5

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04D13E00
		Ram Offset 0x184d14a00
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
		Parameter 1:
			Name: graphWriter
			Type: Stunlock.Sequencer.GraphWriter
			Default Value: 
	Method: Function:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04D13F70
		Ram Offset 0x184d14b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: graphReader
			Type: Stunlock.Sequencer.GraphReader
			Default Value: 
		Parameter 1:
			Name: blackboard
			Type: Stunlock.Sequencer.Blackboard
			Default Value: 
		Parameter 2:
			Name: curveCollection
			Type: ProjectM.CurveCollection
			Default Value: 