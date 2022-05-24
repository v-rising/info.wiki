Type: ProjectM.Sequencer.Node_Lerp:
	Base Class: 
		Stunlock.Sequencer.GraphNodeBase

	Interfaces:

	Field: _InputXName
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _InputYName
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _InputSName
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _Output
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036495B0
		Ram Offset 0x18364a7b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputX
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: inputY
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: inputS
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: output
			Type: System.String
			Default Value: 
	Method: IsNodeValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0364B920
		Ram Offset 0x18364cb20
		Virtual Method Slot: 5

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0364B1B0
		Ram Offset 0x18364c3b0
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
		File Offset 0x0364B3D0
		Ram Offset 0x18364c5d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: graphReader
			Type: Stunlock.Sequencer.GraphReader
			Default Value: 
		Parameter 1:
			Name: blackboard
			Type: Stunlock.Sequencer.Blackboard
			Default Value: 