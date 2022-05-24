Type: Stunlock.Sequencer.FlowConditionFunctions:
	Base Class: 
		System.Object

	Interfaces:

	Method: EvaluateConditions:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02261710
		Ram Offset 0x182262910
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
		File Offset 0x02261570
		Ram Offset 0x182262770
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
		File Offset 0x022614A0
		Ram Offset 0x1822626a0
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
		File Offset 0x02261630
		Ram Offset 0x182262830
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