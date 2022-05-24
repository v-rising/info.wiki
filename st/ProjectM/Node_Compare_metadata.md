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
		File Offset 0x04D12970
		Ram Offset 0x184d13570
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
		File Offset 0x04D0EA90
		Ram Offset 0x184d0f690
		Virtual Method Slot: 5

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04D12280
		Ram Offset 0x184d12e80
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
		File Offset 0x04D12490
		Ram Offset 0x184d13090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: graphReader
			Type: Stunlock.Sequencer.GraphReader
			Default Value: 
		Parameter 1:
			Name: blackboard
			Type: Stunlock.Sequencer.Blackboard
			Default Value: 