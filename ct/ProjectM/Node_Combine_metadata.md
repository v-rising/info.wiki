Type: ProjectM.Sequencer.Node_Combine:
	Base Class: 
		Stunlock.Sequencer.GraphNodeBase

	Interfaces:

	Field: _Output1Guid
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _Output2Guid
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _Output3Guid
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _Input1Guid
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _Input2Guid
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _Input3Guid
		Type: System.String
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _Input4Guid
		Type: System.String
		Offset in Defining Type: 0x40
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036453B0
		Ram Offset 0x1836465b0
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
			Name: input1
			Type: System.String
			Default Value: 
		Parameter 4:
			Name: input2
			Type: System.String
			Default Value: 
		Parameter 5:
			Name: input3
			Type: System.String
			Default Value: 
		Parameter 6:
			Name: input4
			Type: System.String
			Default Value: 
	Method: IsNodeValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x036452F0
		Ram Offset 0x1836464f0
		Virtual Method Slot: 5

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03644760
		Ram Offset 0x183645960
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
		File Offset 0x03644B80
		Ram Offset 0x183645d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: graphReader
			Type: Stunlock.Sequencer.GraphReader
			Default Value: 
		Parameter 1:
			Name: blackboard
			Type: Stunlock.Sequencer.Blackboard
			Default Value: 