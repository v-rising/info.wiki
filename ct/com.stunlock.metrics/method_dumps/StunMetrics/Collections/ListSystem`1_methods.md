Type: ListSystem`1


	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ListSystem`1
	System.Void .ctor(System.Int32 capacity)

		base..ctor()
		StunMetrics.Collections.ListSystem`1/Node<T>[] local3 = new StunMetrics.Collections.ListSystem`1/Node<T>[capacity]
		this._Nodes = local3
		ulong local4 = 0
		ulong local5 = 0

		..ctor(capacity, True, local5) //(Int32 capacity, Boolean resizable, Int32 minFreeIndices)
		this._IdCollection = local4
		this._IdCollection = local4
		this._IdCollection = local4
		StunShared.LinkedNodes`1/GetNextNode<StunMetrics.Collections.ListNodeId> getNextNode = new StunShared.LinkedNodes`1/GetNextNode<StunMetrics.Collections.ListNodeId>()

		getNextNode..ctor()
		getNextNode. = getNextNode
		StunShared.LinkedNodes`1/GetOrderedNode<StunMetrics.Collections.ListNodeId> getOrderedNode = new StunShared.LinkedNodes`1/GetOrderedNode<StunMetrics.Collections.ListNodeId>()

		getOrderedNode..ctor()
		getOrderedNode. = getOrderedNode
		StunShared.LinkedNodes`1/UpdateDoubleNode<StunMetrics.Collections.ListNodeId> updateDoubleNode = new StunShared.LinkedNodes`1/UpdateDoubleNode<StunMetrics.Collections.ListNodeId>()

		updateDoubleNode..ctor()
		updateDoubleNode. = updateDoubleNode
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ListSystem`1
	StunMetrics.Collections.ListNodeId Add(StunMetrics.Collections.ListNodeId& toList, T value, System.Int32 order)

		System.Boolean boolean = .Get()

		if (boolean != False)
		    ulong local8 = 0

		    [instruction error - managed method being called is null]
		    ulong local9 = 0

		    [instruction error - managed method being called is null]

		    if (boolean != False)
		          = boolean.
		        //UNKNOWN CLASS OFFSET READ HERE

		        if (boolean == False)
		            System.Action`1<System.String> logError = StunMetrics.MetricsLogger.LogError

		            System.String string = .ToString()
		              = .

		            System.String string2 = .ToString()

		            System.String string3 = System.String.Concat("Metrics.ListSystem - Add - Trying to add to an invalid list ", string, "! Value: ", string2) //(String str0, String str1, String str2, String str3)

		            logError.Invoke(string3) //(T obj)
		            ulong local17 = 0

		            [instruction error - managed method being called is null]
		            return string3
		        endif
                
		        StunMetrics.Collections.ListSystem`1/Node<T>[] _Nodes = this._Nodes

		        [instruction error - managed method being called is null]

		        if (_Nodes.Length == boolean)
                    goto INSN_1851ECE19
                endif
		        ulong local20 = 0

		        [instruction error - managed method being called is null]
		          = local20.
		          = local9.

		        INSN_1851ECE19:
		        ulong local21 = 0
		          = .

		        System.Globalization.CultureData cultureData = System.Globalization.CultureData.GetCultureData(local21, boolean) //(Int32 culture, Boolean bUseUserOverride)
		        ulong local23 = 0

		        System.Globalization.CultureData cultureData2 = System.Globalization.CultureData.GetCultureData(local23, boolean) //(Int32 culture, Boolean bUseUserOverride)
		          = cultureData2.
		          = local23.
		          = this.
		          = this.

		        StunShared.LinkedNodes`1.AddSorted()
		    endif
            
		      = .
		    System.Action`1<System.String> logError2 = StunMetrics.MetricsLogger.LogError

		    System.String string4 = .ToString()

		    System.String string5 = System.String.Concat("Metrics.ListSystem - Add - Failed to add value! Value: ", string4) //(String str0, String str1)
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ListSystem`1
	System.Boolean RemoveList(StunMetrics.Collections.ListNodeId& listId)

		System.Boolean boolean = this.TryGet()

		if (boolean != False)

		    System.Boolean boolean2 = this.TryGet()

		    if (boolean2 != False)

		        System.Boolean boolean3 = this.Remove()

		        if (boolean3 == False)
		        endif
                
		        return True
		    endif
            
		    ulong local6 = 0
		    return local6
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ListSystem`1
	System.Boolean Remove(StunMetrics.Collections.ListNodeId& fromList, StunMetrics.Collections.ListNodeId nodeId)
		System.UInt32 local4 = nodeId.Index

		System.Boolean boolean = .Return()

		if (boolean != False)
		    StunMetrics.Collections.ListSystem`1/Node<T>[] _Nodes = this._Nodes
		    System.UInt32 local7 = nodeId.Index
		    StunMetrics.Collections.ListSystem`1/Node<T> node = _Nodes[local7]

		    [instruction error - managed method being called is null]

		    if (local7 == 0)
		          = this.

		        StunShared.LinkedNodes`1.Remove()
		    else
		        System.Action`1<System.String> logError = StunMetrics.MetricsLogger.LogError

		        logError.Invoke("Metrics.ListSystem - Remove - node.Id != id") //(T obj)
		    endif
            
		    ulong local13 = 0
		endif
        
		return local13
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ListSystem`1
	StunMetrics.Collections.ListNodeId GetNextNode(StunMetrics.Collections.ListNodeId nodeId)
		ulong local2 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if ("Metrics.ListSystem - GetNextNode - node not active. The linked list is corrupted!" == 0)

		    System.Boolean isActive = this.IsActive(nodeId) //(ListNodeId )

		    if (isActive != False)
		        StunMetrics.Collections.ListSystem`1/Node<T>[] _Nodes = this._Nodes
		        System.UInt32 local6 = nodeId.Index
		        return constant13
		    endif
            
		    System.Action`1<System.String> logError = StunMetrics.MetricsLogger.LogError

		    logError.Invoke("Metrics.ListSystem - GetNextNode - node not active. The linked list is corrupted!") //(T obj)
		endif
        
		ulong local8 = 0

		[instruction error - managed method being called is null]
		return "Metrics.ListSystem - GetNextNode - node not active. The linked list is corrupted!"
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ListSystem`1
	System.Void GetOrderedNode(StunMetrics.Collections.ListNodeId nodeId, StunMetrics.Collections.ListNodeId& next, System.Int32& order)

		if (constant7 != 0)
		    StunMetrics.Collections.ListSystem`1/Node<T>[] _Nodes = this._Nodes
		    System.UInt32 local5 = nodeId.Index
		    next.Index = 0
		    order.m_value = 0
		    return
		endif
        
		System.Action`1<System.String> logError = StunMetrics.MetricsLogger.LogError

		logError.Invoke("StateListSystem - GetOrderedNode - node not active. The linked list is corrupted!") //(T obj)
		ulong local7 = 0

		[instruction error - managed method being called is null]
		next.Index = MetricsLogger
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ListSystem`1
	System.Void UpdateNode(StunMetrics.Collections.ListNodeId nodeId, System.Nullable`1<StunMetrics.Collections.ListNodeId> previous, System.Nullable`1<StunMetrics.Collections.ListNodeId> next)

		if ("Metrics.ListSystem - UpdateNode - node not active. The linked list is corrupted!" != 0)
		    StunMetrics.Collections.ListSystem`1/Node<T>[] _Nodes = this._Nodes
		    System.UInt32 local5 = nodeId.Index
		    StunMetrics.Collections.ListSystem`1/Node<T> node = _Nodes[this]

		    if ( != 0)

		        StunMetrics.Collections.ListNodeId value = previous.Value
		    endif
            

		    if ( == 0)
                goto INSN_1851EDD60
            endif

		    StunMetrics.Collections.ListNodeId value2 = next.Value

		    INSN_1851EDD60:
		      = value2.
		      = next.
		    return
		endif
        
		System.Action`1<System.String> logError = StunMetrics.MetricsLogger.LogError

		logError.Invoke("Metrics.ListSystem - UpdateNode - node not active. The linked list is corrupted!") //(T obj)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ListSystem`1
	System.Boolean IsActive(StunMetrics.Collections.ListNodeId nodeId)

		System.Boolean isValid = .IsValid()
		return isValid



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ListSystem`1
	System.Void Update(StunMetrics.Collections.ListSystem`1/Node<T> nodeId)

		System.Boolean isActive = this.IsActive()

		if (isActive != False)
		    StunMetrics.Collections.ListSystem`1/Node<T>[] _Nodes = this._Nodes
		      = nodeId.
		    _Nodes[0] = constant12
		    _Nodes[2] = 
		    return
		endif
        
		System.Action`1<System.String> logError = StunMetrics.MetricsLogger.LogError

		logError.Invoke("Metrics.ListSystem - Update - node not active") //(T obj)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ListSystem`1
	StunMetrics.Collections.ListSystem`1/Enumerator<T> GetEnumerator(StunMetrics.Collections.ListNodeId list)

		if ( != 0)
		    ulong local2 = 0
		      = list.

		    list..ctor()
		    ulong local3 = 0
		      = local3.

		    list..ctor()
		    this. = 
		    this._Nodes = 



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ListSystem`1
	System.Boolean TryGet(StunMetrics.Collections.ListNodeId nodeId, StunMetrics.Collections.ListSystem`1/Node<T>& node)

		System.Boolean isActive = this.IsActive(nodeId) //(ListNodeId )

		if (isActive != False)
		    StunMetrics.Collections.ListSystem`1/Node<T>[] _Nodes = this._Nodes
		    System.UInt32 local5 = nodeId.Index
		    StunMetrics.Collections.ListSystem`1/Node<T> node = _Nodes[this]
		    node.Id = node
		    node. = 
		    return True
		endif
        
		ulong local7 = 0
		node.Id = local7
		node. = local7
		node. = local7
		node. = local7
		node. = local7
		return local7
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ListSystem`1
	System.Void Clear()
		StunMetrics.Collections.ListSystem`1/Node<T>[] _Nodes = this._Nodes
		System.Int32 length = _Nodes.Length
		ulong local4 = 0

		System.Array.Clear(_Nodes, local4, length) //(Array array, Int32 index, Int32 length)

		.Clear()
		return
		throw new System.NullReferenceException()


