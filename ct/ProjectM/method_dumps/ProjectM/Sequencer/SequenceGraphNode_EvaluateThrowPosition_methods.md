Type: SequenceGraphNode_EvaluateThrowPosition


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_EvaluateThrowPosition
	ProjectM.CurveInstance get_Curve()
		ProjectM.CurveInstance _Curve = this._Curve
		return _Curve



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_EvaluateThrowPosition
	System.Void set_Curve(ProjectM.CurveInstance value)
		this._Curve = value



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_EvaluateThrowPosition
	ProjectM.Sequencer.GraphFunction get_NodeType()
		return 44



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_EvaluateThrowPosition
	System.Void .ctor()
		ulong local1 = 0

		UnityEngine.Vector2 zero = UnityEngine.Vector2.zero

		base..ctor()
		Stunlock.Sequencer.BlackboardRegisterType[] local4 = new Stunlock.Sequencer.BlackboardRegisterType[4]

		local4 = new Stunlock.Sequencer.BlackboardRegisterType[] {1, 3, 3, 1}
		System.Int32 1 = 1

		base.InitSockets(local4, 1) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_EvaluateThrowPosition
	System.Void .ctor(UnityEngine.Vector2 position)

		base..ctor(position) //(Vector2 position)
		Stunlock.Sequencer.BlackboardRegisterType[] local3 = new Stunlock.Sequencer.BlackboardRegisterType[4]

		local3 = new Stunlock.Sequencer.BlackboardRegisterType[] {1, 3, 3, 1}
		System.Int32 1 = 1

		base.InitSockets(local3, 1) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_EvaluateThrowPosition
	Stunlock.Sequencer.BlackboardRegisterType[] ValidSocketInTypes(System.Int32 index)

		if (index != 0)

		    if (index != 3)
		        Stunlock.Sequencer.BlackboardRegisterType[] local2 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		        local2[0] = 3
		        return local2
		    endif
            
		    Stunlock.Sequencer.BlackboardRegisterType[] local3 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		    local3[0] = 1
		    return local3
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_EvaluateThrowPosition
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

		    if ( != 3)
		          = local4.

		        .Add()
		    endif
            
		    local4. = 3
		endif
        

		.Dispose()

		if (local11 != 0)
            goto INSN_183669486
        endif
		System.Boolean local12 =  > 0
		return local12
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_183669486:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_EvaluateThrowPosition
	System.Boolean CalculateInSocketTypes(Stunlock.Sequencer.BlackboardRegisterType newSocketType, System.Int32 index, System.Collections.Generic.List`1<System.String>& changedSockets)
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()
		changedSockets._items = list
		ulong local5 = 0
		return local5


