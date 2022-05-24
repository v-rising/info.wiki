Type: ProjectM.Sequencer.Node_HealthFromEntity:
	Base Class: 
		Stunlock.Sequencer.GraphNodeBase

	Interfaces:

	Field: _InputName
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _OutputName1
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _OutputName2
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _OutputName3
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
		Parameter 3:
			Name: output3
			Type: System.String
			Default Value: 
	Method: IsNodeValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03649530
		Ram Offset 0x18364a730
		Virtual Method Slot: 5

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036490A0
		Ram Offset 0x18364a2a0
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
		File Offset 0x03649270
		Ram Offset 0x18364a470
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
			Name: getHealth
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Health>
			Default Value: 