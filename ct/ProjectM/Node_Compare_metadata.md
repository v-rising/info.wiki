Type: ProjectM.Sequencer.Node_Compare:
	Base Class: 
		Stunlock.Sequencer.GraphNodeBase

	Interfaces:

	Field: _InputName1
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _InputName2
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _OutputName
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _CompareType
		Type: ProjectM.Sequencer.CompareType
		Offset in Defining Type: 0x28
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03645B50
		Ram Offset 0x183646d50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: input1
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: input2
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: output
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: compareType
			Type: ProjectM.Sequencer.CompareType
			Default Value: 
	Method: IsNodeValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03641C70
		Ram Offset 0x183642e70
		Virtual Method Slot: 5

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03645460
		Ram Offset 0x183646660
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
		File Offset 0x03645670
		Ram Offset 0x183646870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: graphReader
			Type: Stunlock.Sequencer.GraphReader
			Default Value: 
		Parameter 1:
			Name: blackboard
			Type: Stunlock.Sequencer.Blackboard
			Default Value: 