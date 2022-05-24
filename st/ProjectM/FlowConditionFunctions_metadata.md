Type: Stunlock.Sequencer.FlowConditionFunctions:
	Base Class: 
		System.Object

	Interfaces:

	Method: EvaluateConditions:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x048F85F0
		Ram Offset 0x1848f91f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: evaluationMode
			Type: Stunlock.Sequencer.ConditionsEvaluationMode
			Default Value: 
		Parameter 1:
			Name: conditions
			Type: Unity.Entities.BlobArray`1<Stunlock.Sequencer.ConditionNew>
			Default Value: 
		Parameter 2:
			Name: blackboard
			Type: Stunlock.Sequencer.Blackboard
			Default Value: 
	Method: DoComparison:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x048F8450
		Ram Offset 0x1848f9050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: conditionType
			Type: Stunlock.Sequencer.ConditionType
			Default Value: 
		Parameter 1:
			Name: a
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: b
			Type: System.Int32
			Default Value: 
	Method: DoComparison:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x048F8380
		Ram Offset 0x1848f8f80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: conditionType
			Type: Stunlock.Sequencer.ConditionType
			Default Value: 
		Parameter 1:
			Name: a
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: b
			Type: System.Single
			Default Value: 
	Method: DoComparison:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x048F8510
		Ram Offset 0x1848f9110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: conditionType
			Type: Stunlock.Sequencer.ConditionType
			Default Value: 
		Parameter 1:
			Name: a
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: b
			Type: System.Boolean
			Default Value: 