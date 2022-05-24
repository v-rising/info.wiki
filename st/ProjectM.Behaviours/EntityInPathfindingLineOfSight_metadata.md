Type: ProjectM.Behaviours.EntityInPathfindingLineOfSight:
	Base Class: 
		System.ValueType

	Interfaces:
		ProjectM.Behaviours.IBehaviourTreeCondition

	Field: IgnoreSize
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: EntityRegister
		Type: ProjectM.Behaviours.SharedField`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x4
		Has Default: False

	Method: Evaluate:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0103C560
		Ram Offset 0x18103d160
		Virtual Method Slot: 4

		Parameter 0:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 