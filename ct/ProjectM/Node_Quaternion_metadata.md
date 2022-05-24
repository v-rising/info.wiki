Type: ProjectM.Sequencer.Node_Quaternion:
	Base Class: 
		Stunlock.Sequencer.GraphNodeBase

	Interfaces:

	Field: _OutputName
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _Value
		Type: Unity.Mathematics.quaternion
		Offset in Defining Type: 0x18
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03648180
		Ram Offset 0x183649380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: output
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: Unity.Mathematics.quaternion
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
		File Offset 0x03650340
		Ram Offset 0x183651540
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
		File Offset 0x03650480
		Ram Offset 0x183651680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: graphReader
			Type: Stunlock.Sequencer.GraphReader
			Default Value: 
		Parameter 1:
			Name: blackboard
			Type: Stunlock.Sequencer.Blackboard
			Default Value: 