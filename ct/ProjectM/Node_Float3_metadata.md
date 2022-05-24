Type: ProjectM.Sequencer.Node_Float3:
	Base Class: 
		Stunlock.Sequencer.GraphNodeBase

	Interfaces:

	Field: _OutputName
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _Value
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x18
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03647ED0
		Ram Offset 0x1836490d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: output
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: IsNodeValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03644580
		Ram Offset 0x183645780
		Virtual Method Slot: 5

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03647C50
		Ram Offset 0x183648e50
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
		File Offset 0x03647DA0
		Ram Offset 0x183648fa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: graphReader
			Type: Stunlock.Sequencer.GraphReader
			Default Value: 
		Parameter 1:
			Name: blackboard
			Type: Stunlock.Sequencer.Blackboard
			Default Value: 