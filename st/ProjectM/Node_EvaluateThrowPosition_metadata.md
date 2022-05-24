Type: ProjectM.Sequencer.Node_EvaluateThrowPosition:
	Base Class: 
		Stunlock.Sequencer.GraphNodeBase

	Interfaces:

	Field: _InputTName
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _InputStartPosName
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _InputEndPosName
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _InputHeightName
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _Output
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04D10A80
		Ram Offset 0x184d11680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputT
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: inputStartPos
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: inputEndPos
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: inputHeight
			Type: System.String
			Default Value: 
		Parameter 4:
			Name: output
			Type: System.String
			Default Value: 
	Method: IsNodeValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04D14730
		Ram Offset 0x184d15330
		Virtual Method Slot: 5

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04D14130
		Ram Offset 0x184d14d30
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
		File Offset 0x04D14350
		Ram Offset 0x184d14f50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: graphReader
			Type: Stunlock.Sequencer.GraphReader
			Default Value: 
		Parameter 1:
			Name: blackboard
			Type: Stunlock.Sequencer.Blackboard
			Default Value: 