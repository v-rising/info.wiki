Type: SequenceGraphNode_EulerToQuaternion


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_EulerToQuaternion
	ProjectM.Sequencer.AngleType get_AngleType()
		ProjectM.Sequencer.AngleType _AngleType = this._AngleType
		return _AngleType



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_EulerToQuaternion
	System.Void set_AngleType(ProjectM.Sequencer.AngleType value)
		this._AngleType = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_EulerToQuaternion
	ProjectM.Sequencer.GraphFunction get_NodeType()
		return 26



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_EulerToQuaternion
	System.Void .ctor()
		ulong local1 = 0

		UnityEngine.Vector2 zero = UnityEngine.Vector2.zero

		base..ctor()
		Stunlock.Sequencer.BlackboardRegisterType[] local4 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		local4[0] = 3
		System.Int32 1 = 1

		base.InitSockets(local4, 1) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_EulerToQuaternion
	System.Void .ctor(UnityEngine.Vector2 position)

		base..ctor(position) //(Vector2 position)
		Stunlock.Sequencer.BlackboardRegisterType[] local3 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		local3[0] = 3
		System.Int32 1 = 1

		base.InitSockets(local3, 1) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_EulerToQuaternion
	Stunlock.Sequencer.BlackboardRegisterType[] ValidSocketInTypes(System.Int32 index)
		Stunlock.Sequencer.BlackboardRegisterType[] local2 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		local2[0] = 3
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_EulerToQuaternion
	System.Boolean CalculateInSocketTypes(Stunlock.Sequencer.BlackboardRegisterType newSocketType, System.Int32 index, System.Collections.Generic.List`1<System.String>& changedSockets)
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()
		changedSockets._items = list
		ulong local5 = 0
		return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_EulerToQuaternion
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

		    if ( != 9)
		          = local4.

		        .Add()
		    endif
            
		    local4. = 9
		endif
        

		.Dispose()

		if (local11 != 0)
            goto INSN_183668CE6
        endif
		System.Boolean local12 =  > 0
		return local12
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_183668CE6:


