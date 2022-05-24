Type: ProjectM.Behaviours.BehaviourTreePartials:
	Base Class: 
		System.ValueType

	Interfaces:

	Nested Types:
		ProjectM.Behaviours.BehaviourTreePartials/BehaviourTreeProfilingParams

	Method: Expand:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026941A0
		Ram Offset 0x1826953a0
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
		Parameter 4:
			Name: nodeDataPtr
			Type: ProjectM.Behaviours.NodeDataPtr
			Default Value: 
		Parameter 5:
			Name: shouldTick
			Type: System.Boolean
			Default Value: 
		Parameter 6:
			Name: result
			Type: ProjectM.Behaviours.BehaviourTreeResult
			Default Value: 
	Method: Abort:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02694190
		Ram Offset 0x182695390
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
		Parameter 4:
			Name: nodeDataPtr
			Type: ProjectM.Behaviours.NodeDataPtr
			Default Value: 
	Method: GeneratedExpansion:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02694520
		Ram Offset 0x182695720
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
		Parameter 4:
			Name: nodeDataPtr
			Type: ProjectM.Behaviours.NodeDataPtr
			Default Value: 
		Parameter 5:
			Name: shouldTick
			Type: System.Boolean
			Default Value: 
		Parameter 6:
			Name: result
			Type: ProjectM.Behaviours.BehaviourTreeResult
			Default Value: 
	Method: GeneratedAbortion:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x026941F0
		Ram Offset 0x1826953f0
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
		Parameter 4:
			Name: nodeDataPtr
			Type: ProjectM.Behaviours.NodeDataPtr
			Default Value: 
	Method: GetTriedToTickNonTickableNodeException:
		Accessibility: Private
		Return Type: System.InvalidOperationException
		File Offset 0x02697BB0
		Ram Offset 0x182698db0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: ProjectM.Behaviours.BehaviourTreeNode
			Default Value: 
		Parameter 1:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 