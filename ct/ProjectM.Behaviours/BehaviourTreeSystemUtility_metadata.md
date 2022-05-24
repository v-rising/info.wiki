Type: ProjectM.Behaviours.BehaviourTreeSystemUtility:
	Base Class: 
		System.Object

	Interfaces:

	Method: AbortParentNodes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0282E8F0
		Ram Offset 0x18282faf0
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
		File Offset 0x0282E870
		Ram Offset 0x18282fa70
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
		File Offset 0x0282E9F0
		Ram Offset 0x18282fbf0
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