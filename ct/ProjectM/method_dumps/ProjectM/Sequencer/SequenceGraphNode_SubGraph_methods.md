Type: SequenceGraphNode_SubGraph


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_SubGraph
	ProjectM.Sequencer.SequenceGraphData get_GraphData()
		ProjectM.Sequencer.SequenceGraphData _GraphData = this._GraphData
		return _GraphData



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_SubGraph
	System.Void set_GraphData(ProjectM.Sequencer.SequenceGraphData value)
		this._GraphData = value
		ProjectM.Sequencer.SequenceGraphData _GraphData = this._GraphData

		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> inValueOutSockets = _GraphData.GetInValueOutSockets()
		System.Func`2<ProjectM.Sequencer.GraphNodeOutSocket,Stunlock.Sequencer.BlackboardRegisterType> <>9__3_0 = ProjectM.Sequencer.SequenceGraphNode_SubGraph/<>c.<>9__3_0

		if (<>9__3_0 == 0)
		    ProjectM.Sequencer.SequenceGraphNode_SubGraph/<>c <>c = ProjectM.Sequencer.SequenceGraphNode_SubGraph/<>c.<>9
		    System.Func`2<ProjectM.Sequencer.GraphNodeOutSocket,Stunlock.Sequencer.BlackboardRegisterType> func = new System.Func`2<ProjectM.Sequencer.GraphNodeOutSocket,Stunlock.Sequencer.BlackboardRegisterType>()

		    func..ctor(<>c, {'<set_GraphData>b__3_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.Sequencer.SequenceGraphNode_SubGraph/<>c.<>9 = func
		endif
        

		System.Collections.Generic.IEnumerable`1<ProjectM.Sequencer.GraphNodeOutSocket> iEnumerable = System.Linq.Enumerable.Select<ProjectM.Sequencer.GraphNodeOutSocket, Stunlock.Sequencer.BlackboardRegisterType>(inValueOutSockets, <>9__3_0) //(IEnumerable`1 source, Func`2 selector)

		Stunlock.Sequencer.BlackboardRegisterType[] blackboardRegisterTypeArray = System.Linq.Enumerable.ToArray<Stunlock.Sequencer.BlackboardRegisterType>(iEnumerable) //(IEnumerable`1 source)
		ProjectM.Sequencer.SequenceGraphData _GraphData2 = this._GraphData

		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket> outValueInSockets = _GraphData2.GetOutValueInSockets()
		System.Int32 _size = outValueInSockets._size

		base.InitSockets(blackboardRegisterTypeArray, _size) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket> _InSockets = this._InSockets
		ulong local16 = 0
		System.Int64 local17 = 32

		if (local16 < )
		    ulong local18 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = _InSockets._items
		     local20 = _items[local17]
		    ulong local21 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items2 = inValueOutSockets._items
		     local23 = _items2[local17]
		      = .
		    local21.m_value = local23
		    System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket> _InSockets2 = this._InSockets
		    local16 += 1
		    local17 += 8

		    if (_InSockets2 == 0)
		    endwhile
            
		    goto INSN_1836719A3
            
		else
		    System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> _OutSockets = this._OutSockets

		    while (local16 < )
		        ulong local26 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items3 = _OutSockets._items
		         local28 = _items3[local17]
		        ulong local29 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items4 = outValueInSockets._items
		         local31 = _items4[local17]
		          = .
		        local29.m_value = local31
		        System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> _OutSockets2 = this._OutSockets
		        local16 += 1
		        local17 += 8
		    endwhile
            
		    return
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_SubGraph
	ProjectM.Sequencer.GraphFunction get_NodeType()
		return 32



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_SubGraph
	System.String get_TopbarClass()
		return "topbar-subgraph"



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_SubGraph
	System.String get_DisplayName()
		ProjectM.Sequencer.SequenceGraphData _GraphData = this._GraphData
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_GraphData, local3) //(Object x, Object y)

		if (boolean == False)

		    System.String displayName = base.DisplayName
		    return displayName
		endif
        
		ProjectM.Sequencer.SequenceGraphData _GraphData2 = this._GraphData

		System.String name = _GraphData2.name

		System.String string = ProjectM.Sequencer.SequenceGraphHelper.ConvertCamelCase(name, True) //(String text, Boolean preserveAcronyms)
		return string
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_SubGraph
	System.Void .ctor()
		ulong local1 = 0

		UnityEngine.Vector2 zero = UnityEngine.Vector2.zero

		base..ctor()
		ulong local4 = 0
		Stunlock.Sequencer.BlackboardRegisterType[] local5 = new Stunlock.Sequencer.BlackboardRegisterType[local4]
		ulong local7 = 0

		base.InitSockets(local5, local7) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_SubGraph
	System.Void .ctor(UnityEngine.Vector2 position)

		base..ctor(position) //(Vector2 position)
		ulong local3 = 0
		Stunlock.Sequencer.BlackboardRegisterType[] local4 = new Stunlock.Sequencer.BlackboardRegisterType[local3]
		ulong local6 = 0

		base.InitSockets(local4, local6) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_SubGraph
	Stunlock.Sequencer.BlackboardRegisterType[] ValidSocketInTypes(System.Int32 index)
		Stunlock.Sequencer.BlackboardRegisterType[] local2 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket> _InSockets = this._InSockets
		ulong local4 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = _InSockets._items
		T t = _items[index]
		  = .
		local2[0] = _items
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_SubGraph
	System.Boolean CalculateInSocketTypes(Stunlock.Sequencer.BlackboardRegisterType newSocketType, System.Int32 index, System.Collections.Generic.List`1<System.String>& changedSockets)
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()
		changedSockets._items = list
		ulong local5 = 0
		return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_SubGraph
	System.Boolean CalculateOutSocketTypes(Stunlock.Sequencer.BlackboardRegisterType[] socketTypes, System.Collections.Generic.List`1<System.String>& changedSockets)
		ProjectM.Sequencer.SequenceGraphData _GraphData = this._GraphData

		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket> outValueInSockets = _GraphData.GetOutValueInSockets()
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()
		changedSockets._items = list
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> _OutSockets = this._OutSockets
		ulong local8 = 0
		System.Int32 32 = 32

		while (local8 < )
		    ulong local9 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = _OutSockets._items
		     local11 = _items[]
		    ulong local12 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items2 = outValueInSockets._items
		     local14 = _items2[]
		      = .

		    if (local11.Length != )
		          = .

		        .Add(list) //(T item)
		    endif
            
		    local11. = 
		    local8 += 1
		    System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> _OutSockets2 = this._OutSockets
		     += 8
		endwhile
        
		System.Boolean local16 = "{il2cpp field on {'constant23' (constant value of type Cpp2IL.Core.Analysis.Il2CppClassIdentifier)}, offset 0x18}" > 0
		return local16
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_SubGraph
	System.String GetOverriddenInSocketName(ProjectM.Sequencer.GraphNodeInSocket inSocket)
		ProjectM.Sequencer.SequenceGraphData _GraphData = this._GraphData
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_GraphData, local4) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.Sequencer.SequenceGraphData _GraphData2 = this._GraphData

		    System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceGraphNode_InValue> nodes = _GraphData2.GetNodes<ProjectM.Sequencer.SequenceGraphNode_InValue>()
		    System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket> _InSockets = this._InSockets
		    ulong local9 = 0
		    System.Int32 32 = 32

		    if (local9 < )
		        ulong local10 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = _InSockets._items
		         local12 = _items[]
		          = .

		        [instruction error - managed method being called is null]

		        if (_items == 0)
		            System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket> _InSockets2 = this._InSockets
		            local9 += 1
		             += 8
		        endwhile
                
		        goto INSN_183671307
                
		        T local16 = _items[3]
		    else
		    endif
            
		    return ""
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_SubGraph
	System.String GetOverriddenOutSocketName(ProjectM.Sequencer.GraphNodeOutSocket outSocket)
		ProjectM.Sequencer.SequenceGraphData _GraphData = this._GraphData
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_GraphData, local4) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.Sequencer.SequenceGraphData _GraphData2 = this._GraphData

		    System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceGraphNode_OutValue> nodes = _GraphData2.GetNodes<ProjectM.Sequencer.SequenceGraphNode_OutValue>()
		    System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> _OutSockets = this._OutSockets
		    ulong local9 = 0
		    System.Int32 32 = 32

		    if (local9 < )
		        ulong local10 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = _OutSockets._items
		         local12 = _items[]
		          = .

		        [instruction error - managed method being called is null]

		        if (_items != 0)
		        endif
                
		        System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> _OutSockets2 = this._OutSockets
		        local9 += 1
		         += 8
		    endwhile
            
		    goto INSN_18367149C
            
		      = local9.
		else
		endif
        
		return ""
		throw new System.NullReferenceException()


