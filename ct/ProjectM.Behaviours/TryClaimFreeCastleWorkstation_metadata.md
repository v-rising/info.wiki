Type: ProjectM.Behaviours.TryClaimFreeCastleWorkstation:
	Base Class: 
		System.ValueType

	Interfaces:
		ProjectM.Behaviours.IInitializableBehaviourTreeNode

	Field: OutRegister
		Type: ProjectM.Behaviours.SharedField`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x0
		Has Default: False

	Method: Initialize:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeResult
		File Offset 0x0227F710
		Ram Offset 0x182280910
		Virtual Method Slot: 4

		Parameter 0:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 
	Method: Succeed:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeResult
		File Offset 0x0227FAC0
		Ram Offset 0x182280cc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 
		Parameter 2:
			Name: candidates
			Type: Unity.Collections.NativeArray`1<Unity.Entities.Entity>
			Default Value: 
	Method: IsPreferred:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0227FA50
		Ram Offset 0x182280c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: workstationPrefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: preferredWorkstations
			Type: Unity.Collections.NativeArray`1<ProjectM.ServantPreferredWorkstationsBuffer>
			Default Value: 