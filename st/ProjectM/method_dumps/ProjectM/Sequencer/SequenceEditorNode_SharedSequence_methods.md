Type: SequenceEditorNode_SharedSequence


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_SharedSequence
	ProjectM.Sequencer.SequenceEditorObject get_SharedSequence()
		ProjectM.Sequencer.SequenceEditorObject _SharedSequence = this._SharedSequence
		return _SharedSequence



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_SharedSequence
	System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode_SharedSequence/BlackboardMapping> get_BlackboardMappings()
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode_SharedSequence/BlackboardMapping> _BlackboardMappings = this._BlackboardMappings
		return _BlackboardMappings



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_SharedSequence
	System.Void set_BlackboardMappings(System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode_SharedSequence/BlackboardMapping> value)
		this._BlackboardMappings = value



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_SharedSequence
	System.String get_ExtendedName()
		ProjectM.Sequencer.SequenceEditorObject _SharedSequence = this._SharedSequence
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_SharedSequence, local3) //(Object x, Object y)

		if (boolean == False)
		    System.String _Name = this._Name
		    return _Name
		endif
        
		ProjectM.Sequencer.SequenceEditorObject _SharedSequence2 = this._SharedSequence

		System.String name = _SharedSequence2.name
		return name
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_SharedSequence
	System.String get_IconClass()
		return "node-sequence-icon"



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_SharedSequence
	System.Single GetDuration()
		return constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_SharedSequence
	ProjectM.Sequencer.NodeStatus GetNodeStatus()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode_SharedSequence/BlackboardMapping> _BlackboardMappings = this._BlackboardMappings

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

		        System.Boolean boolean2 = _Sequence.TryGetBlackboardParameter(local2, local3) //(String guid, BlackboardParameter& outParameter)

		        if (boolean2 == False)
		            local3 += 1
		        else
		            local3 += 1
		        endif
                

		        .Dispose()

		        if (constant22 != 0)
                    goto INSN_184CB9E5C
                endif

		        if (local3 == 0)
                    goto INSN_184CB9E0A
                endif
		        System.Int32 -1 = 4294967295

		        if ( != 115)
                    goto INSN_184CB9E0A
                endif
		        return local3

		        INSN_184CB9E0A:
		        ulong local18 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Equality(local3, local18) //(Object x, Object y)
		        System.Boolean local20 = boolean3 != False
		        boolean3 = local20
		        return boolean3
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_184CB9E5C:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_SharedSequence
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode_SharedSequence/BlackboardMapping> list = new System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode_SharedSequence/BlackboardMapping>()

		list..ctor()
		this._BlackboardMappings = list
		this._ExposeIdentifier = ""

		base..ctor()
		return


