Type: ProjectM.Behaviours.GenericCombatMovement:
	Base Class: 
		System.ValueType

	Interfaces:
		ProjectM.Behaviours.IInitializableBehaviourTreeNode
		ProjectM.Behaviours.ITickableBehaviourTreeNode
		ProjectM.Behaviours.IAbortableBehaviourTreeNode

	Field: CombatAreaRelocateDistance
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: CollisionChangeDirectionCooldown
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: EntityRegister
		Type: ProjectM.Behaviours.SharedField`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x8
		Has Default: False

	Field: ExitReasonRegister
		Type: ProjectM.Behaviours.SharedField`1<System.Int32>
		Offset in Defining Type: 0xC
		Has Default: False

	Field: LastBlockTimeRegister
		Type: ProjectM.Behaviours.PrivateField`1<System.Double>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: LastStuckCheckTime
		Type: ProjectM.Behaviours.PrivateField`1<System.Double>
		Offset in Defining Type: 0x14
		Has Default: False

	Method: Initialize:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeResult
		File Offset 0x02845190
		Ram Offset 0x182846390
		Virtual Method Slot: 4

		Parameter 0:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 
	Method: Tick:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeResult
		File Offset 0x02845360
		Ram Offset 0x182846560
		Virtual Method Slot: 5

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
		File Offset 0x02845030
		Ram Offset 0x182846230
		Virtual Method Slot: 6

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
		File Offset 0x02845110
		Ram Offset 0x182846310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: ProjectM.Behaviours.BehaviourTreeResult
			Default Value: 
		Parameter 1:
			Name: exitReason
			Type: ProjectM.Behaviours.GenericCombatMovementExitReason
			Default Value: 
		Parameter 2:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 3:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 
	Method: Cleanup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02845040
		Ram Offset 0x182846240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 