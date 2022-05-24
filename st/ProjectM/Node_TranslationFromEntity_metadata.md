Type: ProjectM.Sequencer.Node_TranslationFromEntity:
	Base Class: 
		Stunlock.Sequencer.GraphNodeBase

	Interfaces:

	Field: _InputName
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _Output1Name
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _Output2Name
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FE6550
		Ram Offset 0x180fe7150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: input
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: output1
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: output2
			Type: System.String
			Default Value: 
	Method: IsNodeValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04D11050
		Ram Offset 0x184d11c50
		Virtual Method Slot: 5

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04D1F660
		Ram Offset 0x184d20260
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
		File Offset 0x04D1F8B0
		Ram Offset 0x184d204b0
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
			Name: getLocalToWorld
			Type: Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.LocalToWorld>
			Default Value: 