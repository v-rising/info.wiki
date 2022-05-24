Type: ProjectM.Behaviours.EvaluateCastOptions:
	Base Class: 
		System.ValueType

	Interfaces:
		ProjectM.Behaviours.IInitializableBehaviourTreeNode
		ProjectM.Behaviours.ITickableBehaviourTreeNode
		ProjectM.Behaviours.IAbortableBehaviourTreeNode

	Field: CastOptionsPrefab
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x0
		Has Default: False

	Field: RequestEntityRegister
		Type: ProjectM.Behaviours.PrivateField`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x4
		Has Default: False

	Field: OutTargetEntityRegister
		Type: ProjectM.Behaviours.SharedField`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x8
		Has Default: False

	Field: OutAbilityIndexRegister
		Type: ProjectM.Behaviours.SharedField`1<System.Int32>
		Offset in Defining Type: 0xC
		Has Default: False

	Field: OutInterruptOnTargetDeathRegister
		Type: ProjectM.Behaviours.SharedField`1<System.Boolean>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: OutCooldownRegister
		Type: ProjectM.Behaviours.SharedField`1<System.Single>
		Offset in Defining Type: 0x14
		Has Default: False

	Method: Initialize:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeResult
		File Offset 0x0283D1B0
		Ram Offset 0x18283e3b0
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
		File Offset 0x0283D530
		Ram Offset 0x18283e730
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
		File Offset 0x0283D060
		Ram Offset 0x18283e260
		Virtual Method Slot: 6

		Parameter 0:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 