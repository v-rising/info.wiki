Type: ChunkSummaryBuilder


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.ChunkSummaryBuilder
	ProjectM.Shared.ChunkSummaryBuilder/TreeNodeId StartChild(ProjectM.Shared.ChunkSummaryBuilder/NodeType nodeType, System.Object nodeIdentifier, System.Single resourceMultiplier)
		System.Int32 local4 = nodeType.value__
		System.Collections.Generic.Stack`1<ProjectM.Shared.ChunkSummaryBuilder/TreeNodeData> _ParentStack = this._ParentStack
		ProjectM.Shared.ChunkSummaryBuilder/TreeNodeData _CurrentNode = this._CurrentNode

		_ParentStack.Push(_CurrentNode) //(T item)
		ProjectM.Shared.ChunkSummaryBuilder/TreeNodeData _CurrentNode2 = this._CurrentNode
		System.Int32 _NodeCounter = this._NodeCounter

		if (_CurrentNode2 == 0)
		else
		    System.Collections.Generic.List`1<ProjectM.Shared.ChunkSummaryBuilder/TreeNodeId> children = _CurrentNode2.Children
		endif
        

		children.Add()
		ProjectM.Shared.ChunkSummaryBuilder/TreeNodeData treeNodeData = new ProjectM.Shared.ChunkSummaryBuilder/TreeNodeData()

		treeNodeData..ctor()
		treeNodeData.NodeIdentifier = nodeIdentifier
		treeNodeData.TreeNodeId = _NodeCounter
		treeNodeData.ResourceMultiplier = resourceMultiplier
		treeNodeData.NodeType = local4
		ProjectM.Shared.ChunkSummaryBuilder/TreeNodeData _CurrentNode3 = this._CurrentNode
		ulong local14 = 0

		if (_CurrentNode3 == 0)
            goto INSN_182D1FD68
        endif
		ProjectM.Shared.ChunkSummaryBuilder/TreeNodeId treeNodeId = _CurrentNode3.TreeNodeId

		..ctor(treeNodeId) //(T value)

		INSN_182D1FD68:
		treeNodeData.ParentTreeNodeId = local14
		System.Collections.Generic.Dictionary`2<ProjectM.Shared.ChunkSummaryBuilder/TreeNodeId,ProjectM.Shared.ChunkSummaryBuilder/TreeNodeData> rawTreeNodes = this.RawTreeNodes
		throw new System.NullReferenceException()
		this._CurrentNode = treeNodeData
		return _NodeCounter
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.ChunkSummaryBuilder
	System.Void EndChild()
		System.Collections.Generic.Stack`1<ProjectM.Shared.ChunkSummaryBuilder/TreeNodeData> _ParentStack = this._ParentStack

		ProjectM.Shared.ChunkSummaryBuilder/TreeNodeData treeNodeData = _ParentStack.Pop()
		this._CurrentNode = treeNodeData
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.ChunkSummaryBuilder
	System.Void Dispose()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.ChunkSummaryBuilder
	System.Void ProcessChild(UnityEngine.Object obj, System.Int32 quantity, System.Single resourceMultiplier)
		ulong local4 = 0
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(obj, local6) //(Object x, Object y)

		if (boolean == False)

		    if (obj != 0)

		        if (obj == 0)
		            //UNKNOWN CLASS OFFSET READ HERE
		            //UNKNOWN CLASS OFFSET READ HERE

		            if ( == Component)
		            else
		                ulong local8 = 0
		            endif
                    

		            if (obj == 0)
                        goto INSN_182D1F56B
                    endif
		            //UNKNOWN CLASS OFFSET READ HERE

		            if ( != Component)
                        goto INSN_182D1F53F
                    endif

		            INSN_182D1F53F:
		            ulong local9 = 0

		            UnityEngine.GameObject gameObject = obj.gameObject
		        endif
                
		    endif
            
		    ulong local13 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(local4, local13) //(Object x, Object y)

		    if (boolean2 != False)
                goto INSN_182D1F613
            endif

		    if (boolean2 == False)
                goto INSN_182D1F5EF
            endif

		    System.String name = obj.name

		    this.AddResourceProvider()

		    INSN_182D1F5EF:
		endif
        
		return

		INSN_182D1F613:

		ProjectM.Shared.IChunkSummaryDataSource[] components = .GetComponents<ProjectM.Shared.IChunkSummaryDataSource>()

		if (components.Length <= 1)
            goto INSN_182D1F69E
        endif
		ProjectM.Shared.ChunkSummaryBuilder/TreeNodeData _CurrentNode = this._CurrentNode

		if (_CurrentNode == 0)
            goto INSN_182D1F69E
        endif

		if (_CurrentNode.ChildSummaryType != local4)
            goto INSN_182D1F69E
        endif

		ProjectM.Shared.ChunkSummaryBuilder/TreeNodeId treeNodeId = this.StartChild()
		ProjectM.Shared.ChunkSummaryBuilder/TreeNodeData _CurrentNode2 = this._CurrentNode
		_CurrentNode2.ChildSummaryType = 1

		INSN_182D1F69E:
		System.Int32 length = components.Length

		if (local4 >= length)
            goto INSN_182D1F731
        endif
		ProjectM.Shared.IChunkSummaryDataSource iChunkSummaryDataSource = components[local4]
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local23 = 0

		System.String name2 = iChunkSummaryDataSource.name

		this.AddResourceProvider()
		local4 += 1

		INSN_182D1F731:

		.Dispose()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.ChunkSummaryBuilder
	System.Void AddResourceProvider(ProjectM.Shared.IChunkSummaryDataSource dataSource, UnityEngine.Object obj, System.String name, System.Single resourceMultiplier)
		System.Collections.Generic.HashSet`1<ProjectM.Shared.IChunkSummaryDataSource> _ParentObjects = this._ParentObjects

		System.Boolean boolean = _ParentObjects.Add(dataSource) //(T item)

		if (boolean != False)
		    ulong local7 = 0

		    ProjectM.Shared.ChunkSummaryBuilder/TreeNodeId treeNodeId = this.StartChild()

		    if (local7 < local10)
		        local7 += local7
		        local7 += 1
		    endif
            
		      = treeNodeId.
		    System.Collections.Generic.Stack`1<ProjectM.Shared.ChunkSummaryBuilder/TreeNodeData> _ParentStack = this._ParentStack

		    ProjectM.Shared.ChunkSummaryBuilder/TreeNodeData treeNodeData = _ParentStack.Pop()
		    this._CurrentNode = treeNodeData
		    System.Collections.Generic.HashSet`1<ProjectM.Shared.IChunkSummaryDataSource> _ParentObjects2 = this._ParentObjects

		    System.Boolean boolean2 = _ParentObjects2.Remove(dataSource) //(T item)
		    return
		    _ParentObjects2 += _ParentObjects2
		    boolean2 += constant14
		endif
        

		System.String string = System.String.Concat("Circular resource referencing on '", name, "'. Breaking infinite loop.") //(String str0, String str1, String str2)

		UnityEngine.Debug.LogError(string) //(Object message)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.ChunkSummaryBuilder
	TRemapping AdjustForRemapping(ProjectM.PrefabGUID key, TRemapping original)
		System.Int32 local3 = key.GuidHash
		System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,UnityEngine.Object> _Remappings = this._Remappings

		System.Boolean boolean = _Remappings.TryGetValue()

		if (boolean != False)

		    if (boolean != False)

		        if (boolean == False)
                    goto INSN_18166625D
                endif
		    else
		    endif
            
		    return original
		    throw new System.NullReferenceException()

		    INSN_18166625D:



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.ChunkSummaryBuilder
	System.Void RegisterRemapping(ProjectM.PrefabGUID from, TRemapping to)
		System.Int32 local3 = from.GuidHash
		System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,UnityEngine.Object> _Remappings = this._Remappings

		_Remappings.set_Item()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.ChunkSummaryBuilder
	System.Void ProcessChunk(UnityEngine.SceneManagement.Scene chunkScene)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		UnityEngine.GameObject[] rootGameObjects = .GetRootGameObjects()
		System.Func`2<UnityEngine.GameObject,System.Collections.Generic.IEnumerable`1<ProjectM.Shared.IChunkSummaryDataSource>> <>9__14_0 = ProjectM.Shared.ChunkSummaryBuilder/<>c.<>9__14_0

		if (<>9__14_0 == 0)
		    ProjectM.Shared.ChunkSummaryBuilder/<>c <>c = ProjectM.Shared.ChunkSummaryBuilder/<>c.<>9
		    System.Func`2<UnityEngine.GameObject,System.Collections.Generic.IEnumerable`1<ProjectM.Shared.IChunkSummaryDataSource>> func = new System.Func`2<UnityEngine.GameObject,System.Collections.Generic.IEnumerable`1<ProjectM.Shared.IChunkSummaryDataSource>>()

		    func..ctor(<>c, {'<ProcessChunk>b__14_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.Shared.ChunkSummaryBuilder/<>c.<>9 = func
		endif
        

		System.Collections.Generic.IEnumerable`1<UnityEngine.GameObject> iEnumerable = System.Linq.Enumerable.SelectMany<UnityEngine.GameObject, ProjectM.Shared.IChunkSummaryDataSource>(rootGameObjects, <>9__14_0) //(IEnumerable`1 source, Func`2 selector)
		System.Collections.Generic.HashSet`1<UnityEngine.GameObject> hashSet = new System.Collections.Generic.HashSet`1<UnityEngine.GameObject>()

		hashSet..ctor()

		if (hashSet == 0)
            goto INSN_182D1FACD
        endif
		ulong local13 = 0

		if (hashSet == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local15 = 0
		endif
        

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean != False)
            goto INSN_182D1FA9C
        endif

		UnityEngine.GameObject gameObject = hashSet.gameObject

		System.Boolean boolean2 = hashSet.Add(gameObject) //(T item)
		endwhile
    
		goto INSN_182D1FBF8
    

		UnityEngine.Debug.LogWarning("Hmm? What?") //(Object message)

		INSN_182D1FACD:
		local3 += 1
		ulong local24 = 0

		if (hashSet == 0)
        goto INSN_182D1FB1A
    endif

		INSN_182D1FB1A:

		if (constant72 != 0)
        goto INSN_182D1FBFE
    endif

		if (local3 == 0)
        goto INSN_182D1FB35
    endif
		System.Int32 -1 = 4294967295

		INSN_182D1FB35:

		System.Collections.Generic.HashSet`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean3 = .MoveNext()

		if (boolean3 == False)
        goto INSN_182D1FBA2
    endif
		System.Int64 local29 = 1

		.ProcessChild(local2, local29, 1) //(Object obj, Int32 quantity, Single resourceMultiplier)

		INSN_182D1FBA2:

		.Dispose()

		if (constant87 != 0)
        goto INSN_182D1FC09
    endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182D1FBF8:
		throw new System.NullReferenceException()

		INSN_182D1FBFE:

		INSN_182D1FC09:



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.ChunkSummaryBuilder
	System.Void SetChildSummaryType(ProjectM.Shared.ChunkSummaryBuilder/ChildSummaryType summaryType)
		ProjectM.Shared.ChunkSummaryBuilder/TreeNodeData _CurrentNode = this._CurrentNode
		_CurrentNode.ChildSummaryType = summaryType
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.ChunkSummaryBuilder
	ProjectM.Shared.ChunkSummaryBuilder/ChildGroupBuilder ProcessChildGroup(System.Object groupIdentifier, ProjectM.Shared.ChunkSummaryBuilder/ChildSummaryType yieldType, System.Single resourceMultiplier)
		ulong local4 = 0
		System.Int32 local5 = yieldType.value__
		System.Int32 1 = 1

		ProjectM.Shared.ChunkSummaryBuilder/TreeNodeId treeNodeId = this.StartChild(1, groupIdentifier, resourceMultiplier) //(NodeType nodeType, Object nodeIdentifier, Single resourceMultiplier)
		ProjectM.Shared.ChunkSummaryBuilder/TreeNodeData _CurrentNode = this._CurrentNode
		_CurrentNode.ChildSummaryType = local5
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.ChunkSummaryBuilder
	System.Void AddProvidedResouce(UnityEngine.Object resource, System.Single bestAmount, System.Single resourceMultiplier)
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(resource, local5) //(Object x, Object y)

		if (boolean != False)
		    System.Collections.Generic.Stack`1<ProjectM.Shared.ChunkSummaryBuilder/TreeNodeData> _ParentStack = this._ParentStack

		    System.Boolean boolean2 = System.Linq.Enumerable.Any<ProjectM.Shared.ChunkSummaryBuilder/TreeNodeData>(_ParentStack) //(IEnumerable`1 source)

		    if (boolean2 != False)
		        System.Collections.Generic.Stack`1<ProjectM.Shared.ChunkSummaryBuilder/TreeNodeData> _ParentStack2 = this._ParentStack

		        ProjectM.Shared.ChunkSummaryBuilder/TreeNodeData treeNodeData = _ParentStack2.Peek()
		        System.Object nodeIdentifier = treeNodeData.NodeIdentifier

		        if (nodeIdentifier == 0)
                    goto INSN_182D1F01D
                endif
		        //UNKNOWN CLASS OFFSET READ HERE
		        System.Int64 local13 = 1
		        ulong local15 = 0
		    else

		        INSN_182D1F01D:
		        ulong local16 = 0
		    endif
            
		    ulong local18 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Equality(local16, local18) //(Object x, Object y)

		    if (boolean3 == False)
                goto INSN_182D1F05A
            endif

		    INSN_182D1F05A:

		    System.String name = local16.name

		    System.String string = System.String.Concat("Resource was null in parent ", name) //(String str0, String str1)

		    UnityEngine.Debug.LogError(string) //(Object message)
		endif
        

		ProjectM.Shared.ChunkSummaryBuilder/TreeNodeId treeNodeId = this.StartChild()
		ProjectM.Shared.ChunkSummaryBuilder/TreeNodeData _CurrentNode = this._CurrentNode
		_CurrentNode.ResourceData.ResourceObject = resource
		ProjectM.Shared.ChunkSummaryBuilder/TreeNodeData _CurrentNode2 = this._CurrentNode
		_CurrentNode2.ResourceData = bestAmount
		System.Collections.Generic.Stack`1<ProjectM.Shared.ChunkSummaryBuilder/TreeNodeData> _ParentStack3 = this._ParentStack

		ProjectM.Shared.ChunkSummaryBuilder/TreeNodeData treeNodeData2 = _ParentStack3.Pop()
		this._CurrentNode = treeNodeData2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.ChunkSummaryBuilder
	System.Void .ctor()
		this._NodeCounter = 1
		System.Collections.Generic.Stack`1<ProjectM.Shared.ChunkSummaryBuilder/TreeNodeData> stack = new System.Collections.Generic.Stack`1<ProjectM.Shared.ChunkSummaryBuilder/TreeNodeData>()

		stack..ctor()
		this._ParentStack = stack
		System.Collections.Generic.HashSet`1<ProjectM.Shared.IChunkSummaryDataSource> hashSet = new System.Collections.Generic.HashSet`1<ProjectM.Shared.IChunkSummaryDataSource>()

		hashSet..ctor()
		this._ParentObjects = hashSet
		System.Collections.Generic.List`1<ProjectM.Shared.ChunkSummaryBuilder/TreeNodeId> list = new System.Collections.Generic.List`1<ProjectM.Shared.ChunkSummaryBuilder/TreeNodeId>()

		list..ctor()
		this.RootNodes = list
		System.Collections.Generic.Dictionary`2<ProjectM.Shared.ChunkSummaryBuilder/TreeNodeId,ProjectM.Shared.ChunkSummaryBuilder/TreeNodeData> dictionary = new System.Collections.Generic.Dictionary`2<ProjectM.Shared.ChunkSummaryBuilder/TreeNodeId,ProjectM.Shared.ChunkSummaryBuilder/TreeNodeData>()

		dictionary..ctor()
		this.RawTreeNodes = dictionary
		System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,UnityEngine.Object> dictionary2 = new System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,UnityEngine.Object>()

		dictionary2..ctor()
		this._Remappings = dictionary2

		this.Dispose()
		return


