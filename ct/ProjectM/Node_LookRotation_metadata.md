Type: ProjectM.Sequencer.Node_LookRotation:
	Base Class: 
		Stunlock.Sequencer.GraphNodeBase

	Interfaces:

	Field: _InputForwardName
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _InputUpName
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _OutputName
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027E2C80
		Ram Offset 0x1827e3e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputForwardVector
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: inputUpVector
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: output
			Type: System.String
			Default Value: 
	Method: IsNodeValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03643190
		Ram Offset 0x183644390
		Virtual Method Slot: 5

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0364BEF0
		Ram Offset 0x18364d0f0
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
		File Offset 0x0364C070
		Ram Offset 0x18364d270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: graphReader
			Type: Stunlock.Sequencer.GraphReader
			Default Value: 
		Parameter 1:
			Name: blackboard
			Type: Stunlock.Sequencer.Blackboard
			Default Value: 