Type: ProjectM.Behaviours.ApproachEntity:
	Base Class: 
		System.ValueType

	Interfaces:
		ProjectM.Behaviours.ITickableBehaviourTreeNode
		ProjectM.Behaviours.IAbortableBehaviourTreeNode

	Field: TargetMinDistance
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: TargetMaxDistance
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: TargetGoalDistance
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: SucceedOnTargetReached
		Type: System.Boolean
		Offset in Defining Type: 0xC
		Has Default: False

	Field: EntityRegister
		Type: ProjectM.Behaviours.SharedField`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x10
		Has Default: False

	Method: Tick:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeResult
		File Offset 0x02690750
		Ram Offset 0x182691950
		Virtual Method Slot: 4

		Parameter 0:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 
	Method: Abort:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02690640
		Ram Offset 0x182691840
		Virtual Method Slot: 5

		Parameter 0:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 
	Method: Exit:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeResult
		File Offset 0x02690720
		Ram Offset 0x182691920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: ProjectM.Behaviours.BehaviourTreeResult
			Default Value: 
		Parameter 1:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 2:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 
	Method: Cleanup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02690650
		Ram Offset 0x182691850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 