Type: ProjectM.Behaviours.DelayUntilDamageTakenConstantAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: HealthLossThreshold
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02837900
		Ram Offset 0x182838b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: healthLossThreshold
			Type: System.Single
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x02837830
		Ram Offset 0x182838a30
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x02837960
		Ram Offset 0x182838b60
		Virtual Method Slot: 5
