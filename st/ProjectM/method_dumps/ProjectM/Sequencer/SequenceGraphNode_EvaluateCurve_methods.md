Type: SequenceGraphNode_EvaluateCurve


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_EvaluateCurve
	ProjectM.CurveInstance get_Curve()
		ProjectM.CurveInstance _Curve = this._Curve
		return _Curve



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_EvaluateCurve
	System.Void set_Curve(ProjectM.CurveInstance value)
		this._Curve = value



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_EvaluateCurve
	ProjectM.Sequencer.GraphFunction get_NodeType()
		return 43



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_EvaluateCurve
	System.Void .ctor()
		ulong local1 = 0

		UnityEngine.Vector2 zero = UnityEngine.Vector2.zero

		base..ctor()
		Stunlock.Sequencer.BlackboardRegisterType[] local4 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		local4[0] = 1
		System.Int32 1 = 1

		base.InitSockets(local4, 1) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_EvaluateCurve
	System.Void .ctor(UnityEngine.Vector2 position)

		base..ctor(position) //(Vector2 position)
		Stunlock.Sequencer.BlackboardRegisterType[] local3 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		local3[0] = 1
		System.Int32 1 = 1

		base.InitSockets(local3, 1) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_EvaluateCurve
	Stunlock.Sequencer.BlackboardRegisterType[] ValidSocketInTypes(System.Int32 index)
		Stunlock.Sequencer.BlackboardRegisterType[] local2 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		local2[0] = 1
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_EvaluateCurve
	System.Boolean CalculateOutSocketTypes(Stunlock.Sequencer.BlackboardRegisterType[] socketTypes, System.Collections.Generic.List`1<System.String>& changedSockets)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()
		changedSockets._items = list
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> _OutSockets = this._OutSockets

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local3.

		    if (boolean != "{il2cpp array field socketTypes->}")
		          = local3.

		        .Add()
		    endif
            
		    Stunlock.Sequencer.BlackboardRegisterType local10 = socketTypes[0]
		    local3. = local10
		endif
        

		.Dispose()

		if (local11 != 0)
            goto INSN_184CC50E8
        endif
		System.Boolean local12 =  > 0
		return local12
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184CC50E8:


