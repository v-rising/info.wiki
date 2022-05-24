Type: SequenceGraphNode_CameraTargetEntity


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_CameraTargetEntity
	ProjectM.Sequencer.GraphFunction get_NodeType()
		return 7



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_CameraTargetEntity
	System.Void .ctor()
		ulong local1 = 0

		UnityEngine.Vector2 zero = UnityEngine.Vector2.zero

		this..ctor(zero) //(Vector2 position)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_CameraTargetEntity
	System.Void .ctor(UnityEngine.Vector2 position)
		ulong local3 = 0
		ulong local4 = 0

		base..ctor(position) //(Vector2 position)
		ulong local6 = 0
		Stunlock.Sequencer.BlackboardRegisterType[] local7 = new Stunlock.Sequencer.BlackboardRegisterType[local6]
		System.Int32 1 = 1

		base.InitSockets(local7, 1) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> _OutSockets = this._OutSockets

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    local3. = 10
		endif
        

		.Dispose()

		if (local13 != 0)
            goto INSN_184CC36C3
        endif
		return
		throw new System.NullReferenceException()

		INSN_184CC36C3:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_CameraTargetEntity
	Stunlock.Sequencer.BlackboardRegisterType[] ValidSocketInTypes(System.Int32 index)



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_CameraTargetEntity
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

		    if ( != 10)
		          = local4.

		        .Add()
		    endif
            
		    local4. = 10
		endif
        

		.Dispose()

		if (local11 != 0)
            goto INSN_184CC34E6
        endif
		System.Boolean local12 =  > 0
		return local12
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184CC34E6:


