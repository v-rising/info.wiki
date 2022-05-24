Type: ProjectM.Behaviours.BehaviourTreePartials:
	Base Class: 
		System.ValueType

	Interfaces:

	Nested Types:
		ProjectM.Behaviours.BehaviourTreePartials/BehaviourTreeProfilingParams

	Method: Expand:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00EAA930
		Ram Offset 0x180eab530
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
		File Offset 0x00EAA920
		Ram Offset 0x180eab520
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
		File Offset 0x00EAACB0
		Ram Offset 0x180eab8b0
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
		File Offset 0x00EAA980
		Ram Offset 0x180eab580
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
		File Offset 0x00EAE340
		Ram Offset 0x180eaef40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: ProjectM.Behaviours.BehaviourTreeNode
			Default Value: 
		Parameter 1:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 