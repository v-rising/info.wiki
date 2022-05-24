Type: BehaviourTreeSystemUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystemUtility
	static System.Void AbortParentNodes(ProjectM.Behaviours.BehaviourTreeBlob& treeBlob, ProjectM.Behaviours.BehaviourTreeNode& node, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.NodeDataPtr nodeDataPtr = ProjectM.Behaviours.NodeDataPtr.FromBuffer(node) //(BehaviourTreeNode& treeNode)
		ulong local7 = 0
		ulong local8 = 0

		.Abort(treeBlob, node, context, jobData, nodeDataPtr) //(BehaviourTreeBlob& treeBlob, BehaviourTreeNode& node, BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData, NodeDataPtr nodeDataPtr)
		System.UInt16 nodeIndex = node.NodeIndex

		context.SetAborted(nodeIndex) //(UInt16 nodeIndex)

		if (constant3 != 0xFFFF)

		    ProjectM.Behaviours.BehaviourTreeNode parent = node.GetParent(treeBlob) //(BehaviourTreeBlob& treeBlob)

		    ProjectM.Behaviours.NodeDataPtr nodeDataPtr2 = ProjectM.Behaviours.NodeDataPtr.FromBuffer(parent) //(BehaviourTreeNode& treeNode)
		    ulong local15 = 0

		    .Abort(treeBlob, parent, context, jobData, nodeDataPtr2) //(BehaviourTreeBlob& treeBlob, BehaviourTreeNode& node, BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData, NodeDataPtr nodeDataPtr)
		    System.UInt16 nodeIndex2 = parent.NodeIndex

		    context.SetAborted(nodeIndex2) //(UInt16 nodeIndex)

		    if (constant5 == 0xFFFF)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystemUtility
	static System.Void AbortNode(ProjectM.Behaviours.BehaviourTreeBlob& treeBlob, ProjectM.Behaviours.BehaviourTreeNode& node, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.NodeDataPtr nodeDataPtr = ProjectM.Behaviours.NodeDataPtr.FromBuffer(node) //(BehaviourTreeNode& treeNode)
		ulong local7 = 0

		.Abort(treeBlob, node, context, jobData, nodeDataPtr) //(BehaviourTreeBlob& treeBlob, BehaviourTreeNode& node, BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData, NodeDataPtr nodeDataPtr)
		System.UInt16 nodeIndex = node.NodeIndex

		context.SetAborted(nodeIndex) //(UInt16 nodeIndex)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystemUtility
	static System.Void ExternalTransition(ProjectM.Behaviours.BehaviourTreeBlob& treeBlob, ProjectM.Behaviours.GenericEnemyState state, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData, Unity.Entities.DynamicBuffer`1<ProjectM.Behaviours.BehaviourTreeNodeInstanceElement>& runningNodes)
		System.Int32 local5 = state.value__
		ulong local6 = 0

		System.Int32 length = .Length

		if (length > 0)

		    ProjectM.Behaviours.BehaviourTreeNodeInstanceElement item = .Item

		    ProjectM.Behaviours.BehaviourTreeNode item2 = treeBlob.Item

		    ProjectM.Behaviours.BehaviourTreeSystemUtility.AbortParentNodes(treeBlob, item2, context, jobData) //(BehaviourTreeBlob& treeBlob, BehaviourTreeNode& node, BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)
		    local6 += 1

		    System.Int32 length2 = .Length
		endif
        

		.Clear()
		Unity.Entities.Entity subject = context.Subject

		ProjectM.Behaviours.BehaviourTreeState item3 = .Item
		Unity.Entities.Entity subject2 = context.Subject

		.set_Item(subject2, local5) //(Entity entity, T value)
		return


