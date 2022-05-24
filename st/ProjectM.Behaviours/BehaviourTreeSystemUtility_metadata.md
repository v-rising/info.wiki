Type: ProjectM.Behaviours.BehaviourTreeSystemUtility:
	Base Class: 
		System.Object

	Interfaces:

	Method: AbortParentNodes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01031660
		Ram Offset 0x181032260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: treeBlob
			Type: ProjectM.Behaviours.BehaviourTreeBlob
			Default Value: 
		Parameter 1:
			Name: node
			Type: ProjectM.Behaviours.BehaviourTreeNode
			Default Value: 
		Parameter 2:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 3:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 
	Method: AbortNode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010315E0
		Ram Offset 0x1810321e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: treeBlob
			Type: ProjectM.Behaviours.BehaviourTreeBlob
			Default Value: 
		Parameter 1:
			Name: node
			Type: ProjectM.Behaviours.BehaviourTreeNode
			Default Value: 
		Parameter 2:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 3:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 
	Method: ExternalTransition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01031760
		Ram Offset 0x181032360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: treeBlob
			Type: ProjectM.Behaviours.BehaviourTreeBlob
			Default Value: 
		Parameter 1:
			Name: state
			Type: ProjectM.Behaviours.GenericEnemyState
			Default Value: 
		Parameter 2:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 3:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 
		Parameter 4:
			Name: runningNodes
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Behaviours.BehaviourTreeNodeInstanceElement>
			Default Value: 