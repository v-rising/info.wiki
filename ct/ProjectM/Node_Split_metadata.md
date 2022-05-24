Type: ProjectM.Sequencer.Node_Split:
	Base Class: 
		Stunlock.Sequencer.GraphNodeBase

	Interfaces:

	Field: _InputGuid
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _Output1Guid
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _Output2Guid
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _Output3Guid
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _Output4Guid
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03651A50
		Ram Offset 0x183652c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: output1
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: output2
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: output3
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: output4
			Type: System.String
			Default Value: 
		Parameter 4:
			Name: input
			Type: System.String
			Default Value: 
	Method: IsNodeValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x036519B0
		Ram Offset 0x183652bb0
		Virtual Method Slot: 5

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03650E30
		Ram Offset 0x183652030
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
		File Offset 0x03651210
		Ram Offset 0x183652410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: graphReader
			Type: Stunlock.Sequencer.GraphReader
			Default Value: 
		Parameter 1:
			Name: blackboard
			Type: Stunlock.Sequencer.Blackboard
			Default Value: 