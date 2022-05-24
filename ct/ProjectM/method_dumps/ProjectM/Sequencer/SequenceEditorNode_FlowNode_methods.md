Type: SequenceEditorNode_FlowNode


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	System.Int32 get_CurrentVersion()
		return 2



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	System.String get_ExtendedName()
		Stunlock.Sequencer.FlowTypeEnum _FlowType = this._FlowType
		System.String _Name = this._Name

		System.String string = System.String.Format("[{0}] {1}", _FlowType, _Name) //(String format, Object arg0, Object arg1)
		return string
		System.Single _Speed = this._Speed
		System.String _Name2 = this._Name

		System.String string2 = System.String.Format("[{0}] {1} ({2}x)", string, _Name2, string) //(String format, Object arg0, Object arg1, Object arg2)
		return string2



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	System.String get_IconClass()
		return "flow-icon"



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	System.Int32 get_ChildCount()
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> _ChildNodes = this._ChildNodes

		if (_ChildNodes != 0)
		    System.Int32 _size = _ChildNodes._size
		    return _size
		endif
        
		return _ChildNodes



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	System.Boolean get_HasChildren()
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> _ChildNodes = this._ChildNodes

		if (_ChildNodes == 0)
		    return _ChildNodes
		endif
        
		System.Boolean local2 =  > 0
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> get_ChildNodes()
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> _ChildNodes = this._ChildNodes
		return _ChildNodes



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	Stunlock.Sequencer.FlowTypeEnum get_FlowType()
		Stunlock.Sequencer.FlowTypeEnum _FlowType = this._FlowType
		return _FlowType



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	System.Void set_FlowType(Stunlock.Sequencer.FlowTypeEnum value)
		this._FlowType = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	Stunlock.Sequencer.PlayModeEnum get_PlayMode()
		Stunlock.Sequencer.PlayModeEnum _PlayMode = this._PlayMode
		return _PlayMode



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	System.Void set_PlayMode(Stunlock.Sequencer.PlayModeEnum value)
		this._PlayMode = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	System.Int32 get_Repeats()
		System.Int32 _Repeats = this._Repeats
		return _Repeats



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	System.Void set_Repeats(System.Int32 value)
		this._Repeats = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	System.Single get_Speed()
		System.Single _Speed = this._Speed
		return _Speed



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	System.Void set_Speed(System.Single value)
		this._Speed = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	System.Boolean get_Expanded()
		System.Boolean _Expanded = this._Expanded
		return _Expanded



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	System.Void set_Expanded(System.Boolean value)
		this._Expanded = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	Stunlock.Sequencer.ConditionsEvaluationMode get_EvaluationMode()
		Stunlock.Sequencer.ConditionsEvaluationMode _ConditionsMatch = this._ConditionsMatch
		return _ConditionsMatch



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	System.Collections.Generic.List`1<ProjectM.Sequencer.ConditionItem> get_Conditions()
		System.Collections.Generic.List`1<ProjectM.Sequencer.ConditionItem> _Conditions = this._Conditions
		return _Conditions



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	ProjectM.Sequencer.BlackboardParameterValue get_SpeedParameter()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	System.Void set_SpeedParameter(ProjectM.Sequencer.BlackboardParameterValue value)
		this._SpeedParameter = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	ProjectM.Sequencer.BlackboardParameterValue get_RepeatsParameter()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	System.Void set_RepeatsParameter(ProjectM.Sequencer.BlackboardParameterValue value)
		this._RepeatsParameter = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	Stunlock.Sequencer.FlowNodeSpeedMode get_SpeedMode()
		Stunlock.Sequencer.FlowNodeSpeedMode _SpeedMode = this._SpeedMode
		return _SpeedMode



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	System.Void set_SpeedMode(Stunlock.Sequencer.FlowNodeSpeedMode value)
		this._SpeedMode = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	System.Single GetSpeedInHiearchy()
		System.Single _Speed = this._Speed
		ProjectM.Sequencer.SequenceEditorNode_FlowNode _Parent = this._Parent
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_Parent, local4) //(Object x, Object y)

		if (boolean != False)
		    System.Single local6 = _Speed * _Parent._Speed
		endif
        
		return _Speed
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	System.Single GetDuration()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> _ChildNodes = this._ChildNodes

		if (this._FlowType != local1)

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)
		        ulong local9 = 0

		        System.Boolean boolean2 = UnityEngine.Object.op_Inequality(local1, local9) //(Object x, Object y)

		        if (boolean2 != False)

		            System.Char char = local1.System.IConvertible.ToChar()
		        endif
                

		        .Dispose()

		        if (constant25 != 0)
                    goto INSN_18365B101
                endif
		    else

		        System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		        System.Boolean boolean3 = .MoveNext()

		        if (boolean3 != False)
		            ulong local17 = 0

		            System.Boolean boolean4 = UnityEngine.Object.op_Inequality(local1, local17) //(Object x, Object y)

		            if (boolean4 != False)

		                System.Boolean boolean5 = local1.System.IConvertible.ToBoolean()

		                if (boolean5 == False)

		                    System.Char char2 = local1.System.IConvertible.ToChar()

		                    System.Single single = System.Math.Max()
		                endif
                        

		                .Dispose()

		                if (constant53 != 0)
                            goto INSN_18365B118
                        endif
		            endif
                    
		            return local3
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_18365B101:

		            INSN_18365B118:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	System.Void OnCreate()
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> list = new System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode>()

		list..ctor()
		this._ChildNodes = list
		System.Collections.Generic.List`1<ProjectM.Sequencer.ConditionItem> list2 = new System.Collections.Generic.List`1<ProjectM.Sequencer.ConditionItem>()

		list2..ctor()
		this._Conditions = list2



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	System.Void AddChild(ProjectM.Sequencer.SequenceEditorNode node)
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(node, local3) //(Object x, Object y)

		if (boolean != False)
		    System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> _ChildNodes = this._ChildNodes

		    if (_ChildNodes == 0)
		        System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> list = new System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode>()

		        list..ctor()
		        this._ChildNodes = list
		    endif
            

		    _ChildNodes.Add(node) //(T item)
		    node._Parent = this
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	System.Boolean IsInfiniteDuration()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> _ChildNodes = this._ChildNodes

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    ulong local9 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(local1, local9) //(Object x, Object y)

		    if (boolean2 != False)

		        if ( != 0)
		            local3 += 1
		        else
		            local3 += 1
		        endif
                

		        .Dispose()

		        if (constant24 != 0)
                    goto INSN_18365B512
                endif

		        if (local3 == 0)
                    goto INSN_18365B4F2
                endif
		        System.Int32 -1 = 4294967295

		        if ( != 70)
                    goto INSN_18365B4F2
                endif
		        return local2

		        INSN_18365B4F2:
		        ulong local14 = 0
		        return local14
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_18365B512:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	System.Void AddChildBefore(ProjectM.Sequencer.SequenceEditorNode node, ProjectM.Sequencer.SequenceEditorNode referenceNode)
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> _ChildNodes = this._ChildNodes

		System.Int32 int32 = _ChildNodes.IndexOf(referenceNode) //(T item)
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> _ChildNodes2 = this._ChildNodes

		_ChildNodes2.Insert(int32, node) //(Int32 index, T item)
		node._Parent = this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	System.Void AddChildAfter(ProjectM.Sequencer.SequenceEditorNode node, ProjectM.Sequencer.SequenceEditorNode referenceNode)
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> _ChildNodes = this._ChildNodes

		System.Int32 int32 = _ChildNodes.IndexOf(referenceNode) //(T item)
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> _ChildNodes2 = this._ChildNodes
		System.Int32 local6 = int32 + 1

		_ChildNodes2.Insert(local6, node) //(Int32 index, T item)
		node._Parent = this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	System.Void InsertChild(System.Int32 index, ProjectM.Sequencer.SequenceEditorNode node)
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(node, local4) //(Object x, Object y)

		if (boolean != False)
		    System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> _ChildNodes = this._ChildNodes

		    if (_ChildNodes == 0)
		        System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> list = new System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode>()

		        list..ctor()
		        this._ChildNodes = list
		    endif
            

		    _ChildNodes.Insert(index, node) //(Int32 index, T item)
		    node._Parent = this
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	System.Boolean RemoveChildAt(System.Int32 index)
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> _ChildNodes = this._ChildNodes

		if (index < )

		    _ChildNodes.RemoveAt(index) //(Int32 index)
		    return True
		endif
        
		ulong local3 = 0
		return local3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	System.Int32 GetChildIndex(ProjectM.Sequencer.SequenceEditorNode node)
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> _ChildNodes = this._ChildNodes

		System.Int32 int32 = _ChildNodes.IndexOf(node) //(T item)
		return int32
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	System.Int32 GetMaxChildIndex()
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> _ChildNodes = this._ChildNodes

		if (_ChildNodes == 0)
		    return -1
		endif
        
		System.Int32 _size = _ChildNodes._size
		return _size



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	ProjectM.Sequencer.SequenceEditorNode GetChildAtIndex(System.Int32 index)
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> _ChildNodes = this._ChildNodes

		if (_ChildNodes != 0)
		    System.Int32 _size = _ChildNodes._size

		    if (_size > 0)
		        System.Int32 local4 = _size - 1

		        System.Int32 int32 = System.Math.Min(index, local4) //(Int32 val1, Int32 val2)
		        local4 = int32
		        System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> _ChildNodes2 = this._ChildNodes

		        ProjectM.Sequencer.SequenceEditorNode sequenceEditorNode = System.Linq.Enumerable.ElementAt<ProjectM.Sequencer.SequenceEditorNode>(_ChildNodes2, local4) //(IEnumerable`1 source, Int32 index)
		        return sequenceEditorNode
		    endif
            
		    return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	System.Boolean RemoveChild(ProjectM.Sequencer.SequenceEditorNode node)
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(node, local3) //(Object x, Object y)

		if (boolean != False)
		    System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> _ChildNodes = this._ChildNodes

		    if (_ChildNodes != 0)

		        System.Boolean boolean2 = _ChildNodes.Remove(node) //(T item)

		        if (boolean2 == False)
		            return boolean2
		        endif
                
		        return boolean2
		    endif
            
		    ulong local8 = 0
		    return local8
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	System.Void ClearChildren()
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> _ChildNodes = this._ChildNodes

		if (_ChildNodes != 0)

		    _ChildNodes.Clear()
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	ProjectM.Sequencer.SequenceEditorNode FirstChild()
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> _ChildNodes = this._ChildNodes

		ProjectM.Sequencer.SequenceEditorNode sequenceEditorNode = System.Linq.Enumerable.First<ProjectM.Sequencer.SequenceEditorNode>(_ChildNodes) //(IEnumerable`1 source)
		return sequenceEditorNode



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	ProjectM.Sequencer.SequenceEditorNode LastChild()
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> _ChildNodes = this._ChildNodes

		ProjectM.Sequencer.SequenceEditorNode sequenceEditorNode = System.Linq.Enumerable.Last<ProjectM.Sequencer.SequenceEditorNode>(_ChildNodes) //(IEnumerable`1 source)
		return sequenceEditorNode



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	System.Boolean IsNodeInChildStructure(ProjectM.Sequencer.SequenceEditorNode node)
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> _ChildNodes = this._ChildNodes

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(local3, node) //(Object x, Object y)

		    if (boolean2 == False)

		        if (boolean2 != False)

		            System.Boolean isNodeInChildStructure = boolean2.IsNodeInChildStructure(node) //(SequenceEditorNode node)

		            if (isNodeInChildStructure != False)
		                local5 += 1
		            else
		                local5 += 1
		            else
		                local5 += 1
		            endif
                    

		            .Dispose()

		            if (constant27 != 0)
                        goto INSN_18365B728
                    endif

		            if (local5 == 0)
                        goto INSN_18365B70F
                    endif
		            System.Int32 -1 = 4294967295

		            if ( != 85)
                        goto INSN_18365B70F
                    endif
		            return local4

		            INSN_18365B70F:
		            ulong local19 = 0
		            return local19
		            throw new System.NullReferenceException()

		            INSN_18365B728:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	System.Void ValidateVersion()
		ulong local2 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> _ChildNodes = this._ChildNodes

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    if (local2 != 0)

		        System.Int32 int32 = local2.System.IConvertible.ToInt32()
		    endif
            

		    .Dispose()

		    if (local9 != 0)
                goto INSN_18365BBC1
            endif

		    if (local9 == Object)
                goto INSN_18365BBB0
            endif

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality()

		    INSN_18365BBB0:
		    return
		    throw new System.NullReferenceException()

		    INSN_18365BBC1:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> GetChildNodes(System.Int32 startIndex, System.Int32 endIndex)
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> _ChildNodes = this._ChildNodes
		System.Int32 _size = _ChildNodes._size

		if (startIndex < _size)

		    if (endIndex >= _size)
                goto INSN_18365ADBE
            endif
		    System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> list = new System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode>()

		    list..ctor()
		    System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> _ChildNodes2 = this._ChildNodes
		    ulong local7 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    list.Add()
		    startIndex += 1
		     += 8

		    if (startIndex > endIndex)
		        return list
		    endif
            
		    System.ArgumentOutOfRangeException argumentOutOfRangeException = new System.ArgumentOutOfRangeException()

		    argumentOutOfRangeException..ctor("startIndex", "Index out of range") //(String paramName, String message)

		    INSN_18365ADBE:
		    System.ArgumentOutOfRangeException argumentOutOfRangeException2 = new System.ArgumentOutOfRangeException()

		    argumentOutOfRangeException2..ctor("endIndex", "Index out of range") //(String paramName, String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	System.Void OnVersionChanged(System.Int32 previousVersion, System.Int32 newVersion)

		if (previousVersion < 2)
		    ulong local4 = 0

		    [instruction error - managed method being called is null]
		    this._RepeatsParameter = local6
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
	System.Void .ctor()
		this._Expanded = True
		this._Speed = 1
		this._ExposeIdentifier = ""

		base..ctor()
		return


