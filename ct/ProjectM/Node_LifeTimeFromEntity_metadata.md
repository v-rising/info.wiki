Type: ProjectM.Sequencer.Node_LifeTimeFromEntity:
	Base Class: 
		Stunlock.Sequencer.GraphNodeBase

	Interfaces:

	Field: _InputName
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _OutputAge
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _OutputDuration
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
			Name: input
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: outputAge
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: outputDuration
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
		File Offset 0x0364B9A0
		Ram Offset 0x18364cba0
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
		File Offset 0x0364BB20
		Ram Offset 0x18364cd20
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
			Name: getAge
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Age>
			Default Value: 
		Parameter 3:
			Name: getLifeTime
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.LifeTime>
			Default Value: 