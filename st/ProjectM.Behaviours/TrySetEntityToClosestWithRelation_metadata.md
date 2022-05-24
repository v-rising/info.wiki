Type: ProjectM.Behaviours.TrySetEntityToClosestWithRelation:
	Base Class: 
		System.ValueType

	Interfaces:
		ProjectM.Behaviours.IInitializableBehaviourTreeNode

	Field: Relation
		Type: ProjectM.UnitRelation
		Offset in Defining Type: 0x0
		Has Default: False

	Field: RequireLineOfSight
		Type: System.Boolean
		Offset in Defining Type: 0x4
		Has Default: False

	Field: MaxDistance
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: IncludeSelf
		Type: System.Boolean
		Offset in Defining Type: 0xC
		Has Default: False

	Field: OutRegister
		Type: ProjectM.Behaviours.SharedField`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x10
		Has Default: False

	Method: Initialize:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeResult
		File Offset 0x00B6C440
		Ram Offset 0x180b6d040
		Virtual Method Slot: 4

		Parameter 0:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 