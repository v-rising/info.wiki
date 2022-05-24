Type: ProjectM.Behaviours.DamageTaken:
	Base Class: 
		System.ValueType

	Interfaces:
		ProjectM.Behaviours.IBehaviourTreeCondition

	Field: AmountRegister
		Type: ProjectM.Behaviours.OptionalSharedField`1<System.Single>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: SourceRegister
		Type: ProjectM.Behaviours.OptionalSharedField`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x8
		Has Default: False

	Method: Evaluate:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02837050
		Ram Offset 0x182838250
		Virtual Method Slot: 4

		Parameter 0:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 