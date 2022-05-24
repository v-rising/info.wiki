Type: SequenceEditorObject


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorObject
	System.Int32 get_HashVersion()
		System.Int32 _HashVersion = this._HashVersion
		return _HashVersion



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorObject
	System.Void .ctor()

		base..ctor()
		System.Collections.Generic.List`1<ProjectM.Sequencer.BlackboardParameter> list = new System.Collections.Generic.List`1<ProjectM.Sequencer.BlackboardParameter>()

		list..ctor()
		this._Blackboard = list



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorObject
	System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode_Graph> GetSetupGraphs()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode_Graph> list = new System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode_Graph>()

		list..ctor()
		ProjectM.Sequencer.SequenceEditorNode_FlowNode _RootNode = this._RootNode
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_RootNode, local7) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.Sequencer.SequenceEditorNode_FlowNode _RootNode2 = this._RootNode
		    System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> _ChildNodes = _RootNode2._ChildNodes

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 != False)

		        if (local2 != 0)
		            //UNKNOWN CLASS OFFSET READ HERE
		            ulong local14 = 0

		            if (local2 != 0)

		                System.Boolean hasGraphData = local2.HasGraphData

		                if (hasGraphData != False)
		                      = local2.

		                    if ( == 2)

		                        list.Add(local2) //(T item)
		                    endif
                            

		                    .Dispose()

		                    if (local17 != 0)
                                goto INSN_1836603A8
                            endif
		                endif
                        
		                return list
		                throw new System.NullReferenceException()
		                throw new System.NullReferenceException()

		                INSN_1836603A8:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorObject
	System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> GetExposedNodes()
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> list = new System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode>()

		list..ctor()
		ProjectM.Sequencer.SequenceEditorNode_FlowNode _RootNode = this._RootNode

		this.InternalGetExposedNodes(_RootNode, list) //(SequenceEditorNode node, List`1 exposedNodes)
		return list



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorObject
	System.Collections.Generic.List`1<T> GetNodes()

		if ( == 1)
		endif
        
		  = new ()
		  = this.
		return 
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorObject
	System.Void InternalGetNodes(ProjectM.Sequencer.SequenceEditorNode node, System.Collections.Generic.List`1<T> nodes)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		if (local3 != 0)

		    if (local3 == 0)
                goto INSN_181941D73
            endif
		      = local3.
		endif
        

		if (local3 == 0)
            goto INSN_181941D53
        endif
		  = local3.

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_181941CAC
        endif
		  = boolean.

		INSN_181941CAC:
		ulong local9 = 0

		if (local9 >= local3)
            goto INSN_181941D16
        endif
		local9 += local9

		if (constant30 == IDisposable)
            goto INSN_181941D3C
        endif
		local9 += 1

		INSN_181941D16:
		  = local9.

		if (local4 != 0)
            goto INSN_181941D85
        endif

		INSN_181941D3C:
		 += constant32
		local9 += 312
		local9 += Enumerator

		INSN_181941D53:
		return
		throw new System.NullReferenceException()

		INSN_181941D73:
		throw new System.NullReferenceException()

		INSN_181941D85:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorObject
	System.Void InternalGetExposedNodes(ProjectM.Sequencer.SequenceEditorNode node, System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> exposedNodes)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		if (node._IsExposed != local3)

		    exposedNodes.Add(node) //(T item)
		endif
        
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local5 = 0

		if (node == 0)
            goto INSN_183660542
        endif
		  = node.

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_18366051A
        endif

		this.InternalGetExposedNodes(local3, exposedNodes) //(SequenceEditorNode node, List`1 exposedNodes)

		INSN_18366051A:

		.Dispose()

		if (local10 != 0)
            goto INSN_18366055F
        endif

		INSN_183660542:
		return
		throw new System.NullReferenceException()

		INSN_18366055F:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorObject
	System.Collections.Generic.List`1<ProjectM.Sequencer.BlackboardParameter> GetExposedBlackboardParameters()
		ulong local2 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.BlackboardParameter> list = new System.Collections.Generic.List`1<ProjectM.Sequencer.BlackboardParameter>()

		list..ctor()
		System.Collections.Generic.List`1<ProjectM.Sequencer.BlackboardParameter> _Blackboard = this._Blackboard

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    if ( == 2)

		        list.Add(local2) //(T item)
		    endif
            

		    .Dispose()

		    if (local9 != 0)
                goto INSN_18365FF46
            endif
		    return list
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_18365FF46:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorObject
	ProjectM.Sequencer.SequenceEditorNode_FlowNode get_RootNode()
		ProjectM.Sequencer.SequenceEditorNode_FlowNode _RootNode = this._RootNode
		return _RootNode



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorObject
	System.Collections.Generic.List`1<ProjectM.Sequencer.BlackboardParameter> get_Blackboard()
		System.Collections.Generic.List`1<ProjectM.Sequencer.BlackboardParameter> _Blackboard = this._Blackboard
		return _Blackboard



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorObject
	System.String get_AnimationCollectionGuid()
		System.String _AnimationCollectionGuid = this._AnimationCollectionGuid
		return _AnimationCollectionGuid



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorObject
	System.Void set_AnimationCollectionGuid(System.String value)
		this._AnimationCollectionGuid = value



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorObject
	System.Int32 get_GuidHash()
		System.String _Guid = this._Guid

		System.Object object = _Guid.Clone()
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorObject
	System.String get_Guid()
		System.String _Guid = this._Guid
		return _Guid



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorObject
	System.Void SetRootNode(ProjectM.Sequencer.SequenceEditorNode_FlowNode node)
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(node, local3) //(Object x, Object y)

		if (boolean != False)

		    UnityEngine.Debug.LogWarning("Assigning NULL to _RootNode! Use RemoveRootNode instead.", this) //(Object message, Object context)
		endif
        
		this._RootNode = node



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorObject
	System.Void SortBlackboardParameters()
		System.Collections.Generic.List`1<ProjectM.Sequencer.BlackboardParameter> _Blackboard = this._Blackboard
		System.Comparison`1<ProjectM.Sequencer.BlackboardParameter> comparison = new System.Comparison`1<ProjectM.Sequencer.BlackboardParameter>()

		comparison..ctor(this, {'BlackboardParameterSort' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		_Blackboard.Sort(comparison) //(Comparison`1 comparison)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorObject
	System.Void AddBlackboardParameter(ProjectM.Sequencer.BlackboardParameter parameter)
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.BlackboardParameter> _Blackboard = this._Blackboard

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    local3. = 0
		endif
        

		.Dispose()

		if (local9 != 0)
            goto INSN_18365ED3E
        endif

		.Add()
		System.Comparison`1<ProjectM.Sequencer.BlackboardParameter> comparison = new System.Comparison`1<ProjectM.Sequencer.BlackboardParameter>()

		comparison..ctor()

		local9.Sort(comparison) //(Comparison`1 comparison)
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18365ED3E:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorObject
	System.Boolean BlackboardParameterExists(System.String guid)
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0

		System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(guid) //(String value)

		if (isNullOrWhiteSpace == False)
		    System.Collections.Generic.List`1<ProjectM.Sequencer.BlackboardParameter> _Blackboard = this._Blackboard

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)
		          = local3.

		        System.Boolean boolean2 = System.String.Equals(local3, guid) //(String a, String b)

		        if (boolean2 != False)
		            local5 += 1
		        else
		            local5 += 1
		        endif
                

		        .Dispose()

		        if (constant18 != 0)
                    goto INSN_18365EF08
                endif

		        if (local5 == 0)
                    goto INSN_18365EEEF
                endif
		        System.Int32 -1 = 4294967295

		        if ( != 75)
                    goto INSN_18365EEEF
                endif
		        return local4
		    endif
            
		    ulong local17 = 0
		    return local17
		    throw new System.NullReferenceException()

		    INSN_18365EF08:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorObject
	System.Boolean BlackboardParameterWithNameExists(System.String name)
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.BlackboardParameter> _Blackboard = this._Blackboard

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local3.

		    System.Boolean boolean2 = System.String.Equals(local3, name) //(String a, String b)

		    if (boolean2 != False)
		        local5 += 1
		    else
		        local5 += 1
		    endif
            

		    .Dispose()

		    if (constant17 != 0)
                goto INSN_18365F1F1
            endif

		    if (local5 == 0)
                goto INSN_18365F1D2
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 65)
                goto INSN_18365F1D2
            endif
		    return local4

		    INSN_18365F1D2:
		    ulong local15 = 0
		    return local15
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_18365F1F1:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorObject
	System.Int32 BlackboardParameterSort(ProjectM.Sequencer.BlackboardParameter x, ProjectM.Sequencer.BlackboardParameter y)
		ProjectM.Sequencer.BlackboardParameterCategory category = x.Category

		System.Int32 int32 = .CompareTo()

		if (int32 == 0)
		    local8 = Type

		    System.String string = local8.ToString()
		    local10 = local8
		    x.Type = local10
		    local11 = Type

		    System.String string2 = local11.ToString()
		    local13 = local11
		    y.Type = local13

		    System.Int32 int322 = string.CompareTo(string2) //(String strB)

		    if (int322 == 0)
		        System.String name = x.Name
		        System.String name2 = y.Name

		        System.Int32 int323 = name.CompareTo(name2) //(String strB)
		    endif
            
		    return int32
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorObject
	System.Void DelBlackboardParameter(ProjectM.Sequencer.BlackboardParameter parameter)

		if (this._Blackboard != 0)

		    UnityEngine.Debug.Log("DelBlackboardParameter(BlackboardParameter parameter)") //(Object message)
		    System.Collections.Generic.List`1<ProjectM.Sequencer.BlackboardParameter> _Blackboard = this._Blackboard

		    System.Int32 int32 = _Blackboard.IndexOf(parameter) //(T item)

		    System.String string = .ToString()

		    System.String string2 = System.String.Concat("index = ", string) //(String str0, String str1)

		    UnityEngine.Debug.Log(string2) //(Object message)
		    System.Collections.Generic.List`1<ProjectM.Sequencer.BlackboardParameter> _Blackboard2 = this._Blackboard

		    if (_Blackboard2 != 0)

		        if ( > int32)

		            _Blackboard2.RemoveAt(int32) //(Int32 index)
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorObject
	System.Void DelBlackboardParameter(System.Int32 index)
		System.Collections.Generic.List`1<ProjectM.Sequencer.BlackboardParameter> _Blackboard = this._Blackboard

		if (_Blackboard != 0)

		    if ( > index)

		        _Blackboard.RemoveAt(index) //(Int32 index)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorObject
	System.Boolean MoveNode(ProjectM.Sequencer.SequenceEditorNode node, System.Int32 direction)
		ProjectM.Sequencer.SequenceEditorNode_FlowNode _Parent = node._Parent
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_Parent, local5) //(Object x, Object y)

		if (boolean == False)

		    if (_Parent == 0)
		    else
		        //UNKNOWN CLASS OFFSET READ HERE
		        ulong local9 = 0
		    endif
            
		    ulong local12 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(_Parent, local12) //(Object x, Object y)

		    if (boolean2 != False)
                goto INSN_18366077F
            endif
		    System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> _ChildNodes = _Parent._ChildNodes
		    System.Int32 _size = _ChildNodes._size

		    System.Int32 int32 = _ChildNodes.IndexOf(node) //(T item)
		    direction += int32

		    if (int32 >= _size)
                goto INSN_18366077F
            endif
		    System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> _ChildNodes2 = _Parent._ChildNodes

		    if (int32 >= )
                goto INSN_18366077F
            endif

		    _ChildNodes2.RemoveAt(int32) //(Int32 index)

		    System.Int32 childCount = _Parent.ChildCount

		    if (direction >= childCount)
                goto INSN_183660757
            endif

		    _Parent.InsertChild(direction, node) //(Int32 index, SequenceEditorNode node)

		    INSN_183660757:

		    _Parent.AddChild(node) //(SequenceEditorNode node)
		    System.Int64 local22 = 1
		    return local22
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorObject
	ProjectM.Sequencer.SequenceEditorNode FindNextNode(ProjectM.Sequencer.SequenceEditorNode currentNode, System.Int32 direction)
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(currentNode, local4) //(Object x, Object y)

		if (boolean == False)
		    System.Int64 local6 = 0xFFFFFFFF
		    ProjectM.Sequencer.SequenceEditorNode_FlowNode _Parent = currentNode._Parent
		    ulong local10 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_Parent, local10) //(Object x, Object y)

		    if (boolean2 == False)

		        if (direction > 0)

		            if (boolean2 != False)

		                System.Boolean hasChildren = boolean2.HasChildren

		                if (hasChildren != False)

		                    ProjectM.Sequencer.SequenceEditorNode sequenceEditorNode = boolean2.FirstChild()
		                else
		                    ProjectM.Sequencer.SequenceEditorNode_FlowNode _Parent2 = currentNode._Parent
		                    System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> _ChildNodes = _Parent2._ChildNodes

		                    System.Int32 int32 = _ChildNodes.IndexOf(currentNode) //(T item)
		                    int32 += local6
		                    System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> _ChildNodes2 = _Parent2._ChildNodes

		                    if (_ChildNodes2 != 0)
		                    endif
                            

		                    if (int32 >= _ChildNodes2)
                                goto INSN_18365F5E1
                            endif

		                    if (direction <= 0)
                                goto INSN_18365F5C1
                            endif

		                    if (_ChildNodes2 == 0)
                                goto INSN_18365F5B2
                            endif

		                    if ( == 0)
                                goto INSN_18365F5B2
                            endif

		                    System.Boolean hasChildren2 = _ChildNodes2.HasChildren

		                    if (hasChildren2 == False)
                                goto INSN_18365F5B2
                            endif

		                    ProjectM.Sequencer.SequenceEditorNode sequenceEditorNode2 = _ChildNodes2.FirstChild()

		                    INSN_18365F5B2:

		                    ProjectM.Sequencer.SequenceEditorNode childAtIndex = _Parent2.GetChildAtIndex(int32) //(Int32 index)

		                    INSN_18365F5C1:

		                    ProjectM.Sequencer.SequenceEditorNode childAtIndex2 = _Parent2.GetChildAtIndex(int32) //(Int32 index)
		                    System.Int64 local30 = 1

		                    ProjectM.Sequencer.SequenceEditorNode deepestChild = this.GetDeepestChild(childAtIndex2, local30) //(SequenceEditorNode node, Boolean onlyOpen)

		                    INSN_18365F5E1:

		                    if (deepestChild == 0)
                                goto INSN_18365F626
                            endif

		                    if ( == 0)
                                goto INSN_18365F626
                            endif

		                    System.Boolean hasChildren3 = deepestChild.HasChildren

		                    if (hasChildren3 == False)

		                        INSN_18365F626:

		                        ProjectM.Sequencer.SequenceEditorNode parentNextSibling = this.GetParentNextSibling()
		                    else
		                    endif
                            
		                    return currentNode
		                    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorObject
	ProjectM.Sequencer.SequenceEditorNode GetDeepestChild(ProjectM.Sequencer.SequenceEditorNode node, System.Boolean onlyOpen)

		if (node != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0

		    if (node != 0)
		        //UNKNOWN CLASS OFFSET READ HERE

		        if ( == SequenceEditorNode_FlowNode)
		        else
		            ulong local5 = 0
		        endif
                
		          = node.

		        if (get_Count == 0)
                    goto INSN_18365FD95
                endif

		        if (onlyOpen == False)
                    goto INSN_18365FD52
                endif

		        if ( == 0)
                    goto INSN_18365FD95
                endif

		        INSN_18365FD52:
		          = node.

		        ProjectM.Sequencer.SequenceEditorNode sequenceEditorNode = System.Linq.Enumerable.Last<ProjectM.Sequencer.SequenceEditorNode>()

		        ProjectM.Sequencer.SequenceEditorNode deepestChild = this.GetDeepestChild(sequenceEditorNode, onlyOpen) //(SequenceEditorNode node, Boolean onlyOpen)
		    else
		    endif
            
		    return node
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorObject
	ProjectM.Sequencer.SequenceEditorNode GetParentNextSibling(ProjectM.Sequencer.SequenceEditorNode node)
		ProjectM.Sequencer.SequenceEditorNode_FlowNode _Parent = node._Parent
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_Parent, local4) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.Sequencer.SequenceEditorNode_FlowNode _Parent2 = node._Parent
		    ProjectM.Sequencer.SequenceEditorNode_FlowNode _Parent3 = _Parent2._Parent
		    ulong local9 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_Parent3, local9) //(Object x, Object y)

		    if (boolean2 != False)
		        ProjectM.Sequencer.SequenceEditorNode_FlowNode _Parent4 = _Parent2._Parent
		        System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> _ChildNodes = _Parent4._ChildNodes

		        System.Int32 int32 = _ChildNodes.IndexOf(_Parent2) //(T item)
		        System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> _ChildNodes2 = _Parent4._ChildNodes

		        if (_ChildNodes2 != 0)
		        else
		            ulong local16 = 0
		        endif
                

		        if (local16 >= int32)
                    goto INSN_183660139
                endif

		        ProjectM.Sequencer.SequenceEditorNode parentNextSibling = this.GetParentNextSibling(_Parent2) //(SequenceEditorNode node)
		        return parentNextSibling

		        INSN_183660139:

		        ProjectM.Sequencer.SequenceEditorNode childAtIndex = .GetChildAtIndex()
		    endif
            
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorObject
	System.Boolean CanMoveNode(ProjectM.Sequencer.SequenceEditorNode nodeToMove, ProjectM.Sequencer.SequenceEditorNode destinationNode)
		ulong local3 = 0
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorObject
	System.Void PlaceNode(ProjectM.Sequencer.SequenceEditorNode nodeToPlace, ProjectM.Sequencer.SequenceEditorNode destinationNode)
		ulong local3 = 0

		if (nodeToPlace != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local4 = 0

		    if (nodeToPlace == 0)
                goto INSN_1836608DB
            endif
		    //UNKNOWN CLASS OFFSET READ HERE

		    if ( == SequenceEditorNode_FlowNode)
		    else
		        ulong local5 = 0
		    endif
            
		    //UNKNOWN CLASS OFFSET READ HERE

		    if ( != SequenceEditorNode_FlowNode)
                goto INSN_18366087F
            endif

		    INSN_18366087F:
		    ulong local6 = 0

		    System.Boolean isNodeInChildStructure = nodeToPlace.IsNodeInChildStructure(destinationNode) //(SequenceEditorNode node)

		    if (isNodeInChildStructure == False)
                goto INSN_1836608D4
            endif

		    UnityEngine.Debug.Log("Destination is in nodeToPlace's child structure!") //(Object message)
		    return
		endif
        

		INSN_1836608DB:
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local10 = 0

		if (destinationNode != 0)
            goto INSN_1836609F2
        endif
		ProjectM.Sequencer.SequenceEditorNode_FlowNode _Parent = destinationNode._Parent
		ulong local13 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_Parent, local13) //(Object x, Object y)

		if (boolean == False)
            goto INSN_1836608C4
        endif
		ProjectM.Sequencer.SequenceEditorNode_FlowNode _Parent2 = nodeToPlace._Parent

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_Parent2, _Parent) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_1836608C4
        endif

		System.Int32 childIndex = _Parent.GetChildIndex(destinationNode) //(SequenceEditorNode node)

		System.Int32 childCount = _Parent.ChildCount

		if (childIndex >= childCount)
            goto INSN_183660A3B
        endif
		ulong local22 = 0

		_Parent.InsertChild(childIndex, nodeToPlace) //(Int32 index, SequenceEditorNode node)
		return

		INSN_1836609F2:
		  = local22.

		if ( != _Parent)
            goto INSN_183660A0A
        endif

		INSN_183660A0A:
		ulong local23 = 0
		  = local22.
		ulong local24 = 0

		INSN_183660A3B:

		.AddChild(nodeToPlace) //(SequenceEditorNode node)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorObject
	System.Boolean TryGetNodeByGuid(System.String guid, T& node)
		ProjectM.Sequencer.SequenceEditorNode_FlowNode _RootNode = this._RootNode

		ProjectM.Sequencer.SequenceEditorNode sequenceEditorNode = this.FindNodeByGuid(_RootNode, guid) //(SequenceEditorNode node, String guid)
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(sequenceEditorNode, local7) //(Object x, Object y)

		if (boolean == False)
		    ulong local9 = 0
		    node. = local9
		else

		    if (boolean == False)
		    else

		        if (boolean == False)
                    goto INSN_181941F56
                endif
		    endif
            
		    node. = boolean

		    if (boolean == False)
                goto INSN_181941EF4
            endif

		    if (boolean == False)
                goto INSN_181941F4A
            endif

		    INSN_181941EF4:
		endif
        

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality()
		return boolean2
		throw new System.NullReferenceException()

		INSN_181941F56:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorObject
	System.Boolean TryGetBlackboardParameter(System.String guid, ProjectM.Sequencer.BlackboardParameter& outParameter)
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0

		System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(guid) //(String value)

		if (isNullOrWhiteSpace == False)
		    System.Collections.Generic.List`1<ProjectM.Sequencer.BlackboardParameter> _Blackboard = this._Blackboard

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)
		          = local4.

		        [instruction error - managed method being called is null]

		        if (boolean != False)
		            outParameter. = local4
		            local6 += 1
		        else
		            local6 += 1
		        endif
                

		        .Dispose()

		        if (constant19 != 0)
                    goto INSN_183660DB3
                endif

		        if (local6 == 0)
                    goto INSN_183660D86
                endif
		        System.Int32 -1 = 4294967295

		        if ( != 86)
                    goto INSN_183660D86
                endif
		    else
		        outParameter. = local6
		        ulong local19 = 0
		    endif
            
		    return local19
		    throw new System.NullReferenceException()

		    INSN_183660DB3:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorObject
	ProjectM.Sequencer.SequenceEditorNode FindNodeByGuid(ProjectM.Sequencer.SequenceEditorNode node, System.String guid)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		[instruction error - managed method being called is null]

		if (local4 == 0)
		    System.Collections.Generic.Dictionary`2<System.String,ProjectM.Sequencer.SequenceEditorNode> _CachedNodes = this._CachedNodes

		    if (_CachedNodes == 0)
		        System.Collections.Generic.Dictionary`2<System.String,ProjectM.Sequencer.SequenceEditorNode> dictionary = new System.Collections.Generic.Dictionary`2<System.String,ProjectM.Sequencer.SequenceEditorNode>()

		        dictionary..ctor()
		        this._CachedNodes = dictionary
		        System.Collections.Generic.Dictionary`2<System.String,ProjectM.Sequencer.SequenceEditorNode> _CachedNodes2 = this._CachedNodes
		    endif
            

		    System.Boolean boolean = _CachedNodes.TryGetValue(guid, local3) //(TKey key, TValue& value)

		    if (boolean == False)
                goto INSN_18365F7F2
            endif
		    ulong local11 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(local3, local11) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_18365F7F2
            endif

		    INSN_18365F7F2:
		    ulong local14 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Inequality(node, local14) //(Object x, Object y)

		    if (boolean3 == False)
                goto INSN_18365F9D4
            endif
		    System.String _Guid = node._Guid
		    System.Int32 3 = 3

		    System.Boolean boolean4 = _Guid.Equals(guid, 3) //(String value, StringComparison comparisonType)

		    if (boolean4 != False)
                goto INSN_18365F9B4
            endif

		    if (boolean4 == False)
                goto INSN_18365F9D4
            endif
		      = boolean4.

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean5 = .MoveNext()

		    if (boolean5 == False)
                goto INSN_18365F95E
            endif

		    ProjectM.Sequencer.SequenceEditorNode sequenceEditorNode = this.FindNodeByGuid(local4, guid) //(SequenceEditorNode node, String guid)
		    ulong local25 = 0

		    System.Boolean boolean6 = UnityEngine.Object.op_Inequality(sequenceEditorNode, local25) //(Object x, Object y)

		    if (boolean6 == False)
                goto INSN_18365F8C0
            endif
		    System.Collections.Generic.Dictionary`2<System.String,ProjectM.Sequencer.SequenceEditorNode> _CachedNodes3 = this._CachedNodes
		    throw new System.NullReferenceException()
		    local3 += 1

		    INSN_18365F95E:
		    local3 += 1

		    .Dispose()

		    if (constant54 != 0)
                goto INSN_18365F9F9
            endif

		    if (local3 == 0)
                goto INSN_18365F9D4
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 193)
                goto INSN_18365F9D4
            endif

		    INSN_18365F9B4:
		    System.Collections.Generic.Dictionary`2<System.String,ProjectM.Sequencer.SequenceEditorNode> _CachedNodes4 = this._CachedNodes
		    throw new System.NullReferenceException()
		else
		    ulong local33 = 0
		endif
        
		return local33
		throw new System.NullReferenceException()

		INSN_18365F9F9:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorObject
	System.Void ValidateVersion()
		ProjectM.Sequencer.SequenceEditorNode_FlowNode _RootNode = this._RootNode

		System.Single duration = _RootNode.GetDuration()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorObject
	System.Void OnBeforeSerialize()
		ProjectM.Sequencer.SequenceEditorNode_FlowNode _RootNode = this._RootNode

		System.Single duration = _RootNode.GetDuration()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorObject
	System.Void OnAfterDeserialize()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorObject
	System.String FindUniqueBlackboardParameterName(System.String name)
		ulong local2 = 0

		System.String string = this.FindUniqueBlackboardParameterName2(name, name, local2) //(String originalName, String tryName, Int32 level)
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorObject
	System.String FindUniqueBlackboardParameterName2(System.String originalName, System.String tryName, System.Int32 level)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0
		 += 1
		System.Collections.Generic.List`1<ProjectM.Sequencer.BlackboardParameter> _Blackboard = this._Blackboard

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local4.

		    [instruction error - managed method being called is null]

		    if (boolean != False)

		        System.String string = .ToString()

		        System.String string2 = System.String.Concat(originalName, "_", string) //(String str0, String str1, String str2)

		        System.String string3 = this.FindUniqueBlackboardParameterName2()
		        local5 += 1
		    else
		        local5 += 1
		    endif
            

		    .Dispose()

		    if (constant21 != 0)
                goto INSN_18365FC28
            endif

		    if (local5 == 0)
                goto INSN_18365FC17
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 95)
                goto INSN_18365FC17
            endif
		    return local5

		    INSN_18365FC17:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_18365FC28:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorObject
	System.String ProjectM.Sequencer.ISequenceEditorObject.get_name()

		System.String name = base.name
		return name


