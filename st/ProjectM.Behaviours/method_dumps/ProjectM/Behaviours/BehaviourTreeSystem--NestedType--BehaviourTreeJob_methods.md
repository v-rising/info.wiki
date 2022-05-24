Type: BehaviourTreeJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/BehaviourTreeJob
	System.Void Execute(System.Int32 index)
		System.Int32 80 = 80
		ulong local3 = 0
		System.Int32 4 = 4
		System.Int32 2 = 2

		..ctor(4, 2) //(Int32 initialCapacity, Allocator allocator)
		this. = local3

		T item = .Item
		  = .
		this. = local3

		T item2 = .Item

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		Unity.Entities.DynamicBuffer`1<T> item4 = .Item

		ProjectM.Behaviours.BehaviourTreeInstance item5 = .Item

		..ctor()

		ProjectM.Behaviours.BehaviourTree item6 = .Item

		ProjectM.Behaviours.BehaviourTreeBlob value = .Value

		this.UpdateBehaviourTree()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/BehaviourTreeJob
	System.Void UpdateBehaviourTree(ProjectM.Behaviours.BehaviourTreeBlob& treeBlob, ProjectM.Behaviours.BehaviourTreeExpansionContext& context)

		System.Int32 length = .Length

		if (length != 0)

		    Unity.Collections.NativeArray`1<T> nativeArray = .ToNativeArray()

		    if (nativeArray <= 0)
                goto INSN_180B6614A
            endif
		    ulong local7 = 0
		    System.Void* local8 = nativeArray.m_Buffer

		    System.Boolean isAborted = context.IsAborted()

		    if (isAborted == False)

		        this.Expand()
		    endif
            

		    if (isAborted == False)
		    else
		        ulong local11 = 0
		        ulong local12 = 0

		        this.Expand(treeBlob, local12, context) //(BehaviourTreeBlob& treeBlob, UInt16 nodeIndex, BehaviourTreeExpansionContext& context)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/BehaviourTreeJob
	System.Void Expand(ProjectM.Behaviours.BehaviourTreeBlob& treeBlob, System.UInt16 nodeIndex, ProjectM.Behaviours.BehaviourTreeExpansionContext& context)

		ProjectM.Behaviours.BehaviourTreeNode item = treeBlob.Item
		ulong local5 = 0

		ProjectM.Behaviours.NodeDataPtr nodeDataPtr = ProjectM.Behaviours.NodeDataPtr.FromBuffer(item) //(BehaviourTreeNode& treeNode)
		ProjectM.Behaviours.BehaviourTreeNodeType type = item.Type

		if (type <= 10)
		    local5 += constant6

		    this.ExpandRoot(treeBlob, item, context, nodeDataPtr) //(BehaviourTreeBlob& treeBlob, BehaviourTreeNode& node, BehaviourTreeExpansionContext& context, NodeDataPtr nodeDataPtr)

		    this.ExpandSequence(treeBlob, item, context, nodeDataPtr) //(BehaviourTreeBlob& treeBlob, BehaviourTreeNode& node, BehaviourTreeExpansionContext& context, NodeDataPtr nodeDataPtr)

		    this.ExpandSelector(treeBlob, item, context, nodeDataPtr) //(BehaviourTreeBlob& treeBlob, BehaviourTreeNode& node, BehaviourTreeExpansionContext& context, NodeDataPtr nodeDataPtr)

		    this.ExpandRandom(treeBlob, item, context) //(BehaviourTreeBlob& treeBlob, BehaviourTreeNode& node, BehaviourTreeExpansionContext& context)

		    this.ExpandRandomSelector(treeBlob, item, context, nodeDataPtr) //(BehaviourTreeBlob& treeBlob, BehaviourTreeNode& node, BehaviourTreeExpansionContext& context, NodeDataPtr nodeDataPtr)

		    this.ExpandInverter(treeBlob, item, context) //(BehaviourTreeBlob& treeBlob, BehaviourTreeNode& node, BehaviourTreeExpansionContext& context)

		    this.ExpandSucceeder(treeBlob, item, context) //(BehaviourTreeBlob& treeBlob, BehaviourTreeNode& node, BehaviourTreeExpansionContext& context)

		    this.ExpandFailer(treeBlob, item, context) //(BehaviourTreeBlob& treeBlob, BehaviourTreeNode& node, BehaviourTreeExpansionContext& context)

		    this.ExpandRepeater(treeBlob, item, context, nodeDataPtr) //(BehaviourTreeBlob& treeBlob, BehaviourTreeNode& node, BehaviourTreeExpansionContext& context, NodeDataPtr nodeDataPtr)

		    this.ExpandParallel(treeBlob, item, context, nodeDataPtr) //(BehaviourTreeBlob& treeBlob, BehaviourTreeNode& node, BehaviourTreeExpansionContext& context, NodeDataPtr nodeDataPtr)

		    this.ExpandTransition(treeBlob, item, context, nodeDataPtr) //(BehaviourTreeBlob& treeBlob, BehaviourTreeNode& node, BehaviourTreeExpansionContext& context, NodeDataPtr nodeDataPtr)
		else

		    this.ExpandAction(treeBlob, item, context, nodeDataPtr) //(BehaviourTreeBlob& treeBlob, BehaviourTreeNode& node, BehaviourTreeExpansionContext& context, NodeDataPtr nodeDataPtr)
		endif
        
		return
		System.Int64 local23 = 0
		System.Int64 local24 =  * 0
		  = local23.



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/BehaviourTreeJob
	System.Void ReturnTo(ProjectM.Behaviours.BehaviourTreeBlob& treeBlob, ProjectM.Behaviours.BehaviourTreeNode& node, System.UInt16 childNodeIndex, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeResult result)

		ProjectM.Behaviours.NodeDataPtr nodeDataPtr = ProjectM.Behaviours.NodeDataPtr.FromBuffer(node) //(BehaviourTreeNode& treeNode)
		ProjectM.Behaviours.BehaviourTreeNodeType type = node.Type

		if (type <= 9)
		    childNodeIndex += constant2

		    this.ReturnToSequence()

		    this.ReturnToSelector()

		    this.ReturnToRandom()

		    this.ReturnToRandomSelector()

		    this.ReturnToInverter()

		    this.ReturnToSucceeder()

		    this.ReturnToFailer()

		    this.ReturnToRepeater()

		    this.ReturnToParallel()
		else

		    this.ExpandAction()
		endif
        
		return
		nodeDataPtr += constant22



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/BehaviourTreeJob
	System.Void ExpandRoot(ProjectM.Behaviours.BehaviourTreeBlob& treeBlob, ProjectM.Behaviours.BehaviourTreeNode& node, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.NodeDataPtr nodeDataPtr)

		if ( != 0)
		    ulong local5 = 0

		    System.UInt16 item = .Item

		    this.Expand()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/BehaviourTreeJob
	System.Void ExpandTransition(ProjectM.Behaviours.BehaviourTreeBlob& treeBlob, ProjectM.Behaviours.BehaviourTreeNode& node, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.NodeDataPtr nodeDataPtr)

		ProjectM.Behaviours.Transition transition = .Read<ProjectM.Behaviours.Transition>()

		this.Transition()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/BehaviourTreeJob
	System.Void Transition(ProjectM.Behaviours.BehaviourTreeBlob& treeBlob, ProjectM.Behaviours.BehaviourTreeNode& node, ProjectM.Behaviours.GenericEnemyState newState, ProjectM.Behaviours.BehaviourTreeExpansionContext& context)
		System.Int32 local5 = newState.value__
		ulong local6 = 0

		System.Int32 length = .Length

		if (length > 0)

		    ProjectM.Behaviours.BehaviourTreeNodeInstanceElement item = .Item

		    ProjectM.Behaviours.BehaviourTreeNode item2 = treeBlob.Item

		    ProjectM.Behaviours.BehaviourTreeSystemUtility.AbortNode()
		    local6 += 1

		    System.Int32 length2 = .Length
		endif
        

		.Clear()

		ProjectM.Behaviours.BehaviourTreeState item3 = .Item

		.set_Item()

		ProjectM.Behaviours.BehaviourTreeSystemUtility.AbortParentNodes()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/BehaviourTreeJob
	System.Void ReturnToRoot(ProjectM.Behaviours.BehaviourTreeBlob& treeBlob, ProjectM.Behaviours.BehaviourTreeNode& node, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.NodeDataPtr nodeDataPtr, ProjectM.Behaviours.BehaviourTreeResult result)



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/BehaviourTreeJob
	System.Void ExpandSequence(ProjectM.Behaviours.BehaviourTreeBlob& treeBlob, ProjectM.Behaviours.BehaviourTreeNode& node, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.NodeDataPtr nodeDataPtr)
		ulong local5 = 0

		System.UInt16 item = .Item

		this.Expand()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/BehaviourTreeJob
	System.Void ReturnToSequence(ProjectM.Behaviours.BehaviourTreeBlob& treeBlob, ProjectM.Behaviours.BehaviourTreeNode& node, System.UInt16 childNodeIndex, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.NodeDataPtr nodeDataPtr, ProjectM.Behaviours.BehaviourTreeResult result)

		System.Boolean boolean = ProjectM.Behaviours.BehaviourTreeUtility.TryGetIndexOf()

		if (constant6 != 1)
		    System.Int32 m_Length = node.Children.m_Length

		    if (local8 != m_Length)
		        local8 += 1

		        System.UInt16 item = .Item

		        this.Expand()
		    else

		        ProjectM.Behaviours.BehaviourTreeNode parent = node.GetParent(treeBlob) //(BehaviourTreeBlob& treeBlob)

		        this.ReturnTo()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/BehaviourTreeJob
	System.Void ExpandParallel(ProjectM.Behaviours.BehaviourTreeBlob& treeBlob, ProjectM.Behaviours.BehaviourTreeNode& node, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.NodeDataPtr nodeDataPtr)

		ProjectM.Behaviours.Parallel parallel = .Read<ProjectM.Behaviours.Parallel>()

		context.WriteToBlackboard<System.Int32>()

		context.WriteToBlackboard<System.Int32>()

		context.WriteToBlackboard<System.Boolean>()
		ulong local12 = 0

		if ( > local12)

		    System.Boolean boolean = context.ReadFromBlackboard<System.Boolean>()

		    if (boolean == False)

		        System.UInt16 item = .Item

		        this.Expand()
		        local12 += 1
		    else

		        context.WriteToBlackboard<System.Boolean>()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/BehaviourTreeJob
	System.Void Err(ProjectM.Behaviours.BehaviourTreeBlob& treeBlob, ProjectM.Behaviours.BehaviourTreeNode& node, System.UInt16 childNodeIndex, Unity.Collections.FixedString128 message, ProjectM.Behaviours.BehaviourTreeExpansionContext& context)
		System.UInt16 nodeIndex = node.NodeIndex

		ProjectM.Behaviours.BehaviourTreeState item = .Item

		Unity.Entities.Entity entity = .CreateEntity()

		.AddComponent<ProjectM.Behaviours.ErroneousBehaviourTreeNode>()

		this.Transition()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/BehaviourTreeJob
	System.Void ReturnToParallel(ProjectM.Behaviours.BehaviourTreeBlob& treeBlob, ProjectM.Behaviours.BehaviourTreeNode& node, System.UInt16 childNodeIndex, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.NodeDataPtr nodeDataPtr, ProjectM.Behaviours.BehaviourTreeResult result)

		ProjectM.Behaviours.Parallel parallel = .Read<ProjectM.Behaviours.Parallel>()
		ProjectM.Behaviours.ParallelPolicy failPolicy = parallel.FailPolicy

		if (parallel != 1)

		    if (parallel == 0)

		        if (parallel != 2)

		            if (parallel != 0)

		                System.Int32 int32 = childNodeIndex.ReadFromBlackboard<System.Int32>()
		                int32 += 1

		                if (int32 != )

		                    childNodeIndex.WriteToBlackboard<System.Int32>()
		                else

		                    ProjectM.Behaviours.BehaviourTreeNode parent = node.GetParent(treeBlob) //(BehaviourTreeBlob& treeBlob)
		                    ulong local14 = 0
		                else
		                    ulong local15 = 0

		                    this.AbortThisAndChildren()

		                    ProjectM.Behaviours.BehaviourTreeNode parent2 = node.GetParent(treeBlob) //(BehaviourTreeBlob& treeBlob)
		                else
		                else

		                    if (failPolicy != 2)

		                        if (failPolicy != 0)

		                            System.Int32 int322 = childNodeIndex.ReadFromBlackboard<System.Int32>()
		                            System.Int32 local19 = int322 + 1

		                            if (local19 != )

		                                childNodeIndex.WriteToBlackboard<System.Int32>()
		                            else

		                                ProjectM.Behaviours.BehaviourTreeNode parent3 = node.GetParent(treeBlob) //(BehaviourTreeBlob& treeBlob)
		                            else
		                                ulong local23 = 0

		                                this.AbortThisAndChildren()

		                                ProjectM.Behaviours.BehaviourTreeNode parent4 = node.GetParent(treeBlob) //(BehaviourTreeBlob& treeBlob)
		                            endif
                                    
		                        endif
                                

		                        this.ReturnTo()
		                    else
		                    endif
                            

		                    Unity.Collections.FixedString128 fixedString128 = Unity.Collections.FixedString128.op_Implicit()
		                    ulong local30 = 0
		                      = fixedString128.

		                    this.Err()
		                endif
                        
		                return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/BehaviourTreeJob
	System.Void ExpandSelector(ProjectM.Behaviours.BehaviourTreeBlob& treeBlob, ProjectM.Behaviours.BehaviourTreeNode& node, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.NodeDataPtr nodeDataPtr)
		ulong local5 = 0

		System.UInt16 item = .Item

		this.Expand()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/BehaviourTreeJob
	System.Void ReturnToSelector(ProjectM.Behaviours.BehaviourTreeBlob& treeBlob, ProjectM.Behaviours.BehaviourTreeNode& node, System.UInt16 childNodeIndex, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.NodeDataPtr nodeDataPtr, ProjectM.Behaviours.BehaviourTreeResult result)

		System.Boolean boolean = ProjectM.Behaviours.BehaviourTreeUtility.TryGetIndexOf()

		if (constant6 != 0)
		    System.Int32 m_Length = node.Children.m_Length

		    if (local8 != m_Length)
		        local8 += 1

		        System.UInt16 item = .Item

		        this.Expand()
		    else

		        if (constant13 != 0xFFFF)

		            ProjectM.Behaviours.BehaviourTreeNode parent = node.GetParent(treeBlob) //(BehaviourTreeBlob& treeBlob)

		            this.ReturnTo()
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/BehaviourTreeJob
	System.Void ExpandRandom(ProjectM.Behaviours.BehaviourTreeBlob& treeBlob, ProjectM.Behaviours.BehaviourTreeNode& node, ProjectM.Behaviours.BehaviourTreeExpansionContext& context)

		Unity.Mathematics.Random random = this.GetRandom()
		System.Int32 m_Length = node.Children.m_Length
		System.UInt32 local7 = random.state
		System.UInt32 local9 = random.state
		System.UInt32 local10 = random.state
		System.UInt32 local11 = random.state

		this.SetRandom()
		local11 = local9
		System.UInt32 local12 = local11 * m_Length

		System.UInt16 item = .Item

		this.Expand()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/BehaviourTreeJob
	System.Void ReturnToRandom(ProjectM.Behaviours.BehaviourTreeBlob& treeBlob, ProjectM.Behaviours.BehaviourTreeNode& node, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.NodeDataPtr nodeDataPtr, ProjectM.Behaviours.BehaviourTreeResult result)

		ProjectM.Behaviours.BehaviourTreeNode parent = node.GetParent(treeBlob) //(BehaviourTreeBlob& treeBlob)

		this.ReturnTo()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/BehaviourTreeJob
	System.Void ExpandRandomSelector(ProjectM.Behaviours.BehaviourTreeBlob& treeBlob, ProjectM.Behaviours.BehaviourTreeNode& node, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.NodeDataPtr nodeDataPtr)

		ProjectM.Behaviours.RandomSelector randomSelector = .Read<ProjectM.Behaviours.RandomSelector>()

		context.WriteToBlackboard<System.Int32>()

		Unity.Mathematics.Random random = this.GetRandom()
		System.Int32 m_Length = node.Children.m_Length
		System.UInt32 local10 = random.state
		System.UInt32 local12 = random.state
		System.UInt32 local13 = random.state
		System.UInt32 local14 = random.state

		this.SetRandom()
		local14 = local12
		System.UInt32 local15 = local14 * m_Length

		System.UInt16 item = .Item

		this.Expand()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/BehaviourTreeJob
	System.Void ReturnToRandomSelector(ProjectM.Behaviours.BehaviourTreeBlob& treeBlob, ProjectM.Behaviours.BehaviourTreeNode& node, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.NodeDataPtr nodeDataPtr, ProjectM.Behaviours.BehaviourTreeResult result)

		ProjectM.Behaviours.RandomSelector randomSelector = .Read<ProjectM.Behaviours.RandomSelector>()

		System.Int32 int32 = context.ReadFromBlackboard<System.Int32>()

		if (constant12 != 0)

		    if (int32 != 20)

		        Unity.Mathematics.Random random = this.GetRandom()
		        System.Int32 m_Length = node.Children.m_Length
		        System.UInt32 local11 = random.state
		        System.UInt32 local13 = random.state
		        System.UInt32 local14 = random.state
		        System.UInt32 local15 = random.state

		        this.SetRandom()
		        System.Int32 local16 = int32 + 1

		        context.WriteToBlackboard<System.Int32>()
		        System.UInt32 local17 = local13 * m_Length

		        System.UInt16 item = .Item

		        this.Expand()
		    else

		        if (constant21 != 0xFFFF)

		            ProjectM.Behaviours.BehaviourTreeNode parent = node.GetParent(treeBlob) //(BehaviourTreeBlob& treeBlob)

		            this.ReturnTo()
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/BehaviourTreeJob
	System.Void ExpandInverter(ProjectM.Behaviours.BehaviourTreeBlob& treeBlob, ProjectM.Behaviours.BehaviourTreeNode& node, ProjectM.Behaviours.BehaviourTreeExpansionContext& context)
		ulong local4 = 0

		System.UInt16 item = .Item

		this.Expand()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/BehaviourTreeJob
	System.Void ReturnToInverter(ProjectM.Behaviours.BehaviourTreeBlob& treeBlob, ProjectM.Behaviours.BehaviourTreeNode& node, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.NodeDataPtr nodeDataPtr, ProjectM.Behaviours.BehaviourTreeResult result)

		if (constant1 != 0)

		    if (constant1 == 1)
		    else
		    endif
            

		    ProjectM.Behaviours.BehaviourTreeNode parent = node.GetParent(treeBlob) //(BehaviourTreeBlob& treeBlob)

		    this.ReturnTo()
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/BehaviourTreeJob
	System.Void ExpandSucceeder(ProjectM.Behaviours.BehaviourTreeBlob& treeBlob, ProjectM.Behaviours.BehaviourTreeNode& node, ProjectM.Behaviours.BehaviourTreeExpansionContext& context)
		ulong local4 = 0

		System.UInt16 item = .Item

		this.Expand()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/BehaviourTreeJob
	System.Void ReturnToSucceeder(ProjectM.Behaviours.BehaviourTreeBlob& treeBlob, ProjectM.Behaviours.BehaviourTreeNode& node, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.NodeDataPtr nodeDataPtr, ProjectM.Behaviours.BehaviourTreeResult result)

		ProjectM.Behaviours.BehaviourTreeNode parent = node.GetParent(treeBlob) //(BehaviourTreeBlob& treeBlob)
		ulong local9 = 0

		this.ReturnTo()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/BehaviourTreeJob
	System.Void ExpandFailer(ProjectM.Behaviours.BehaviourTreeBlob& treeBlob, ProjectM.Behaviours.BehaviourTreeNode& node, ProjectM.Behaviours.BehaviourTreeExpansionContext& context)
		ulong local4 = 0

		System.UInt16 item = .Item

		this.Expand()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/BehaviourTreeJob
	System.Void ReturnToFailer(ProjectM.Behaviours.BehaviourTreeBlob& treeBlob, ProjectM.Behaviours.BehaviourTreeNode& node, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.NodeDataPtr nodeDataPtr, ProjectM.Behaviours.BehaviourTreeResult result)

		ProjectM.Behaviours.BehaviourTreeNode parent = node.GetParent(treeBlob) //(BehaviourTreeBlob& treeBlob)

		this.ReturnTo()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/BehaviourTreeJob
	System.Void ExpandRepeater(ProjectM.Behaviours.BehaviourTreeBlob& treeBlob, ProjectM.Behaviours.BehaviourTreeNode& node, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.NodeDataPtr nodeDataPtr)
		System.UInt16 nodeIndex = node.NodeIndex

		this.RemoveFromRunning(nodeIndex, context) //(UInt16 nodeIndex, BehaviourTreeExpansionContext& context)
		ulong local7 = 0

		System.UInt16 item = .Item

		this.Expand()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/BehaviourTreeJob
	System.Void ReturnToRepeater(ProjectM.Behaviours.BehaviourTreeBlob& treeBlob, ProjectM.Behaviours.BehaviourTreeNode& node, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.NodeDataPtr nodeDataPtr, ProjectM.Behaviours.BehaviourTreeResult result)

		ProjectM.Behaviours.Repeater repeater = .Read<ProjectM.Behaviours.Repeater>()

		if (constant7 == 1)

		    if ( == constant7)
		        System.UInt16 nodeIndex = node.NodeIndex

		        this.RemoveFromRunning(nodeIndex, context) //(UInt16 nodeIndex, BehaviourTreeExpansionContext& context)

		        ProjectM.Behaviours.BehaviourTreeNode item = treeBlob.Item
		        ulong local10 = 0
		    else

		        if (constant7 == 0)

		            if ( == constant7)
		                System.UInt16 nodeIndex2 = node.NodeIndex

		                this.RemoveFromRunning(nodeIndex2, context) //(UInt16 nodeIndex, BehaviourTreeExpansionContext& context)

		                ProjectM.Behaviours.BehaviourTreeNode item2 = treeBlob.Item
		                ulong local15 = 0
		            endif
                    
		            System.UInt16 nodeIndex3 = node.NodeIndex

		            this.ReturnTo(treeBlob, item2, nodeIndex3, context, local15) //(BehaviourTreeBlob& treeBlob, BehaviourTreeNode& node, UInt16 childNodeIndex, BehaviourTreeExpansionContext& context, BehaviourTreeResult result)
		        else
		            System.UInt16 nodeIndex4 = node.NodeIndex
		            ulong local18 = 0
		            ulong local19 = 0

		            this.AddToRunning(nodeIndex4, context, local19) //(UInt16 nodeIndex, BehaviourTreeExpansionContext& context, Boolean shouldTick)
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/BehaviourTreeJob
	System.Void AbortThisAndChildren(ProjectM.Behaviours.BehaviourTreeBlob& treeBlob, ProjectM.Behaviours.BehaviourTreeNode& node, ProjectM.Behaviours.BehaviourTreeExpansionContext& context)
		ulong local4 = 0
		System.Int32 2 = 2

		..ctor(2) //(Allocator allocator)

		.Add()
		ulong local5 = 0

		this.GetRunningChildren()

		System.Int32 length = .Length

		if (length > 0)

		    System.UInt16 item = .Item

		    this.RemoveFromRunning(item, context) //(UInt16 nodeIndex, BehaviourTreeExpansionContext& context)

		    ProjectM.Behaviours.BehaviourTreeNode item2 = treeBlob.Item

		    ProjectM.Behaviours.BehaviourTreeSystemUtility.AbortNode()
		    local5 += 1

		    System.Int32 length2 = .Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/BehaviourTreeJob
	System.Void AddToRunning(System.UInt16 nodeIndex, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, System.Boolean shouldTick)
		ulong local4 = 0

		System.Int32 length = .Length

		if (length > 0)

		    ProjectM.Behaviours.BehaviourTreeNodeInstanceElement item = .Item

		    if (item == nodeIndex)
                goto INSN_180B64060
            endif
		    local4 += 1

		    System.Int32 length2 = .Length
		endif
        

		System.Int32 int32 = .Add(nodeIndex) //(T elem)

		INSN_180B64060:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/BehaviourTreeJob
	System.Void RemoveFromRunning(System.UInt16 nodeIndex, ProjectM.Behaviours.BehaviourTreeExpansionContext& context)
		Unity.Entities.DynamicBuffer`1<ProjectM.Behaviours.BehaviourTreeNodeInstanceElement> runningNodesForSubject = context.RunningNodesForSubject
		ulong local4 = 0

		System.Int32 length = .Length

		if (length > 0)

		    ProjectM.Behaviours.BehaviourTreeNodeInstanceElement item = .Item

		    if (item != nodeIndex)
		        local4 += 1

		        System.Int32 length2 = .Length
		        return
		    endif
            

		    .RemoveAt(local4) //(Int32 index)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/BehaviourTreeJob
	System.Boolean ShouldTick(System.UInt16 nodeIndex, ProjectM.Behaviours.BehaviourTreeExpansionContext& context)
		Unity.Entities.DynamicBuffer`1<ProjectM.Behaviours.BehaviourTreeNodeInstanceElement> runningNodesForSubject = context.RunningNodesForSubject
		ulong local4 = 0

		System.Int32 length = .Length

		if (length > 0)

		    ProjectM.Behaviours.BehaviourTreeNodeInstanceElement item = .Item

		    if (item == nodeIndex)
                goto INSN_180B65EBC
            endif
		    local4 += 1

		    System.Int32 length2 = .Length
		endif
        
		ulong local8 = 0
		return local8

		INSN_180B65EBC:
		return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/BehaviourTreeJob
	System.Boolean IsRunning(System.UInt16 nodeIndex, ProjectM.Behaviours.BehaviourTreeExpansionContext& context)
		Unity.Entities.DynamicBuffer`1<ProjectM.Behaviours.BehaviourTreeNodeInstanceElement> runningNodesForSubject = context.RunningNodesForSubject
		ulong local4 = 0

		System.Int32 length = .Length

		if (length > 0)

		    ProjectM.Behaviours.BehaviourTreeNodeInstanceElement item = .Item

		    if (item == nodeIndex)
                goto INSN_180B6513C
            endif
		    local4 += 1

		    System.Int32 length2 = .Length
		endif
        
		ulong local8 = 0
		return local8

		INSN_180B6513C:
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/BehaviourTreeJob
	System.Void GetRunningChildren(ProjectM.Behaviours.BehaviourTreeBlob& treeBlob, ProjectM.Behaviours.BehaviourTreeNode& node, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, Unity.Collections.NativeList`1<System.UInt16>& result, System.Int32 depth)
		System.UInt16 nodeIndex = node.NodeIndex

		System.Boolean isRunning = this.IsRunning(nodeIndex, context) //(UInt16 nodeIndex, BehaviourTreeExpansionContext& context)

		if (isRunning == False)
		    ulong local9 = 0

		    if ( <= local9)
                goto INSN_180B65094
            endif

		    System.UInt16 item = .Item

		    ProjectM.Behaviours.BehaviourTreeNode item2 = treeBlob.Item

		    this.GetRunningChildren()
		    local9 += 1
		    return
		endif
        

		.Add()

		INSN_180B65094:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/BehaviourTreeJob
	System.Void ExpandAction(ProjectM.Behaviours.BehaviourTreeBlob& treeBlob, ProjectM.Behaviours.BehaviourTreeNode& node, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.NodeDataPtr nodeDataPtr)
		System.UInt16 nodeIndex = node.NodeIndex

		System.Boolean boolean = this.ShouldTick(nodeIndex, context) //(UInt16 nodeIndex, BehaviourTreeExpansionContext& context)
		ProjectM.Behaviours.BehaviourTreePartials _Partials = ProjectM.Behaviours.BehaviourTreeSystem/BehaviourTreeJob._Partials

		.Expand()
		System.UInt16 nodeIndex2 = node.NodeIndex

		if ( != 2)

		    this.RemoveFromRunning(nodeIndex2, context) //(UInt16 nodeIndex, BehaviourTreeExpansionContext& context)

		    ProjectM.Behaviours.BehaviourTreeNode item = treeBlob.Item

		    this.ReturnTo()
		else

		    this.AddToRunning(nodeIndex2, context, True) //(UInt16 nodeIndex, BehaviourTreeExpansionContext& context, Boolean shouldTick)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/BehaviourTreeJob
	System.Void StoreScrubSnapshot(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, System.UInt16 executedNodeIndex, ProjectM.Behaviours.BehaviourSnapshotType snapshotType, System.Nullable`1<ProjectM.Behaviours.BehaviourTreeResult> executionResult)



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/BehaviourTreeJob
	static System.Void .cctor()


