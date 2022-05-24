Type: SequenceGraphNode_Compare


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_Compare
	ProjectM.Sequencer.CompareType get_CompareType()
		ProjectM.Sequencer.CompareType _CompareType = this._CompareType
		return _CompareType



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_Compare
	System.Void set_CompareType(ProjectM.Sequencer.CompareType value)
		this._CompareType = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_Compare
	ProjectM.Sequencer.GraphFunction get_NodeType()
		return 45



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_Compare
	System.Void .ctor()
		ulong local1 = 0

		UnityEngine.Vector2 zero = UnityEngine.Vector2.zero

		base..ctor()
		Stunlock.Sequencer.BlackboardRegisterType[] local4 = new Stunlock.Sequencer.BlackboardRegisterType[2]
		local4[0] = 5
		local4[0] = 5
		System.Int32 1 = 1

		base.InitSockets(local4, 1) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_Compare
	System.Void .ctor(UnityEngine.Vector2 position)

		base..ctor(position) //(Vector2 position)
		Stunlock.Sequencer.BlackboardRegisterType[] local3 = new Stunlock.Sequencer.BlackboardRegisterType[2]
		local3[0] = 5
		local3[0] = 5
		System.Int32 1 = 1

		base.InitSockets(local3, 1) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_Compare
	Stunlock.Sequencer.BlackboardRegisterType[] ValidSocketInTypes(System.Int32 index)
		Stunlock.Sequencer.BlackboardRegisterType[] local2 = new Stunlock.Sequencer.BlackboardRegisterType[3]

		local2 = new Stunlock.Sequencer.BlackboardRegisterType[] {5, 1, 11}
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_Compare
	System.Boolean CalculateOutSocketTypes(Stunlock.Sequencer.BlackboardRegisterType[] socketTypes, System.Collections.Generic.List`1<System.String>& changedSockets)
		ulong local4 = 0
		ulong local5 = 0
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()
		changedSockets._items = list
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> _OutSockets = this._OutSockets

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    if ( != 11)
		          = local4.

		        .Add()
		    endif
            
		    local4. = 11
		endif
        

		.Dispose()

		if (local11 != 0)
            goto INSN_183667CE6
        endif
		System.Boolean local12 =  > 0
		return local12
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_183667CE6:


