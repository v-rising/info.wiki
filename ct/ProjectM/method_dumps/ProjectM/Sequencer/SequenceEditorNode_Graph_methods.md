Type: SequenceEditorNode_Graph


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Graph
	System.Int32 get_CurrentVersion()
		return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Graph
	ProjectM.Sequencer.BlackboardParameterValue get_DurationParameter()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Graph
	System.Void set_DurationParameter(ProjectM.Sequencer.BlackboardParameterValue value)
		this._DurationParameter = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Graph
	ProjectM.Sequencer.SequenceGraphData get_GraphData()
		ProjectM.Sequencer.SequenceGraphData _GraphData = this._GraphData
		return _GraphData



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Graph
	System.Boolean get_HasGraphData()
		ProjectM.Sequencer.SequenceGraphData _GraphData = this._GraphData
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_GraphData, local3) //(Object x, Object y)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Graph
	System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode_Graph/BlackboardGraphMapping> get_InputMappings()
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode_Graph/BlackboardGraphMapping> _InputMappings = this._InputMappings
		return _InputMappings



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Graph
	System.Void set_InputMappings(System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode_Graph/BlackboardGraphMapping> value)
		this._InputMappings = value



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Graph
	System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode_Graph/BlackboardGraphMapping> get_OutputMappings()
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode_Graph/BlackboardGraphMapping> _OutputMappings = this._OutputMappings
		return _OutputMappings



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Graph
	System.Void set_OutputMappings(System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode_Graph/BlackboardGraphMapping> value)
		this._OutputMappings = value



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Graph
	System.Int32 get_NodeCount()
		ProjectM.Sequencer.SequenceGraphData _GraphData = this._GraphData
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_GraphData, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.Sequencer.SequenceGraphData _GraphData2 = this._GraphData
		    System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceGraphNode> _GraphNodes = _GraphData2._GraphNodes

		    if (_GraphNodes != 0)
		        System.Int32 _size = _GraphNodes._size
		        return _size
		    endif
            
		    ulong local8 = 0
		    return local8
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Graph
	System.Void OnCreate()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Graph
	System.Void SetGraphReference(ProjectM.Sequencer.SequenceGraphData graphReference)
		this._GraphData = graphReference



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Graph
	System.Single GetDuration()
		ProjectM.Sequencer.SequenceGraphData _GraphData = this._GraphData
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_GraphData, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.Sequencer.SequenceGraphData _GraphData2 = this._GraphData

		    if (_GraphData2._PlaybackType == 2)
		        ulong local6 = 0
		        return local6
		    endif
            

		    [instruction error - managed method being called is null]
		    return 
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Graph
	ProjectM.Sequencer.NodeStatus GetNodeStatus()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode_Graph/BlackboardGraphMapping> _InputMappings = this._InputMappings

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		T current = enumerator.current
		  = enumerator.
		  = enumerator.

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    if (current != 10)

		        if (current == 9)
		        endif
                
		        ProjectM.Sequencer.SequenceEditorObject _Sequence = this._Sequence

		        System.Boolean boolean2 = _Sequence.TryGetBlackboardParameter(local1, local2) //(String guid, BlackboardParameter& outParameter)

		        if (boolean2 == False)
		            local2 += 1
		        else
		            local2 += 1
		        endif
                

		        .Dispose()

		        if (constant21 != 0)
                    goto INSN_18365C89C
                endif

		        if (local2 == 0)
                    goto INSN_18365C5A8
                endif
		        System.Int32 -1 = 4294967295

		        if (constant23 == 345)
                    goto INSN_18365C6BF
                endif

		        INSN_18365C5A8:

		        System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()
		        T current2 = enumerator2.current
		          = enumerator2.
		          = enumerator2.

		        System.Boolean boolean3 = .MoveNext()

		        if (boolean3 == False)
                    goto INSN_18365C664
                endif

		        System.Boolean boolean4 = .TryGetBlackboardParameter(local1, local2) //(String guid, BlackboardParameter& outParameter)

		        if (boolean4 == False)
                    goto INSN_18365C5F0
                endif

		        if ( != 0)
                    goto INSN_18365C5F0
                endif
		        local15 += 1

		        INSN_18365C664:
		        local15 += 1

		        .Dispose()

		        if (constant42 != 0)
                    goto INSN_18365C8B2
                endif

		        if (local15 == 0)
                    goto INSN_18365C6E3
                endif
		        System.Int32 local26 = local15 - 1

		        if (constant44 != 345)
                    goto INSN_18365C6DA
                endif

		        INSN_18365C6BF:
		        return local23

		        INSN_18365C6DA:

		        INSN_18365C6E3:

		        System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()
		        T current3 = enumerator3.current
		          = enumerator3.
		          = enumerator3.

		        System.Boolean boolean5 = .MoveNext()

		        if (boolean5 == False)
                    goto INSN_18365C7AA
                endif

		        System.Boolean boolean6 = .TryGetBlackboardParameter(local1, local2) //(String guid, BlackboardParameter& outParameter)

		        if (boolean6 == False)
                    goto INSN_18365C740
                endif

		        if ( != 1)
                    goto INSN_18365C740
                endif
		        ulong local35 = 0

		        INSN_18365C7AA:

		        .Dispose()

		        if (constant64 != 0)
                    goto INSN_18365C8C8
                endif

		        if (local35 != 0)
                    goto INSN_18365C87F
                endif

		        System.Boolean boolean7 = UnityEngine.Object.op_Inequality()

		        if (boolean7 == False)
                    goto INSN_18365C889
                endif

		        if ( != 2)
                    goto INSN_18365C889
                endif
		          = boolean7.

		        System.Boolean boolean8 = UnityEngine.Object.op_Inequality()

		        if (boolean8 == False)
                    goto INSN_18365C889
                endif

		        INSN_18365C87F:

		        INSN_18365C889:
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_18365C89C:
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_18365C8B2:
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_18365C8C8:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Graph
	System.Void OnVersionChanged(System.Int32 previousVersion, System.Int32 newVersion)

		if (previousVersion < 1)
		    System.Single _Duration = this._Duration
		    ulong local4 = 0

		    .Float1Value = _Duration
		    this._DurationParameter = local6
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Graph
	System.Void .ctor()

		if (constant1 == 0)
		endif
        
		ulong local1 = 0

		.Float1Value = 1
		this._DurationParameter = local2
		this._Duration = 1
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode_Graph/BlackboardGraphMapping> list = new System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode_Graph/BlackboardGraphMapping>()

		list..ctor()
		this._InputMappings = list
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode_Graph/BlackboardGraphMapping> list2 = new System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode_Graph/BlackboardGraphMapping>()

		list2..ctor()
		this._OutputMappings = list2
		this._ExposeIdentifier = ""

		base..ctor()
		return


