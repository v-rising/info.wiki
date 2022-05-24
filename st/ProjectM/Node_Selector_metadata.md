Type: ProjectM.Sequencer.Node_Selector:
	Base Class: 
		Stunlock.Sequencer.GraphNodeBase

	Interfaces:

	Field: _Input1Guid
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _Input2Guid
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _Input3Guid
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _Output1Guid
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04D163D0
		Ram Offset 0x184d16fd0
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
			Name: input3
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: output1
			Type: System.String
			Default Value: 
	Method: IsNodeValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04D16350
		Ram Offset 0x184d16f50
		Virtual Method Slot: 5

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04D1D860
		Ram Offset 0x184d1e460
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
		File Offset 0x04D1DA80
		Ram Offset 0x184d1e680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: graphReader
			Type: Stunlock.Sequencer.GraphReader
			Default Value: 
		Parameter 1:
			Name: blackboard
			Type: Stunlock.Sequencer.Blackboard
			Default Value: 