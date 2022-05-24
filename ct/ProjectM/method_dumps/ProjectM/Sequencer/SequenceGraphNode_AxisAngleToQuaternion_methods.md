Type: SequenceGraphNode_AxisAngleToQuaternion


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_AxisAngleToQuaternion
	ProjectM.Sequencer.GraphFunction get_NodeType()
		return 27



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_AxisAngleToQuaternion
	System.Void .ctor()
		ulong local1 = 0

		UnityEngine.Vector2 zero = UnityEngine.Vector2.zero

		base..ctor()
		Stunlock.Sequencer.BlackboardRegisterType[] local4 = new Stunlock.Sequencer.BlackboardRegisterType[2]
		local4[0] = 3
		local4[0] = 1
		System.Int32 1 = 1

		base.InitSockets(local4, 1) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_AxisAngleToQuaternion
	System.Void .ctor(UnityEngine.Vector2 position)

		base..ctor(position) //(Vector2 position)
		Stunlock.Sequencer.BlackboardRegisterType[] local3 = new Stunlock.Sequencer.BlackboardRegisterType[2]
		local3[0] = 3
		local3[0] = 1
		System.Int32 1 = 1

		base.InitSockets(local3, 1) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_AxisAngleToQuaternion
	Stunlock.Sequencer.BlackboardRegisterType[] ValidSocketInTypes(System.Int32 index)
		Stunlock.Sequencer.BlackboardRegisterType[] local2 = new Stunlock.Sequencer.BlackboardRegisterType[1]

		if (index != 0)
		    local2[0] = 1
		    return local2
		endif
        
		local2[0] = 3
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_AxisAngleToQuaternion
	System.Boolean CalculateInSocketTypes(Stunlock.Sequencer.BlackboardRegisterType newSocketType, System.Int32 index, System.Collections.Generic.List`1<System.String>& changedSockets)
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()
		changedSockets._items = list
		ulong local5 = 0
		return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_AxisAngleToQuaternion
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

		    if ( != 1)
		          = local4.

		        .Add()
		    endif
            
		    local4. = 9
		endif
        

		.Dispose()

		if (local11 != 0)
            goto INSN_183666C06
        endif
		System.Boolean local12 =  > 0
		return local12
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_183666C06:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_AxisAngleToQuaternion
	Stunlock.Sequencer.SocketDefaultValue GetDefaultValueByType(System.Int32 index, Stunlock.Sequencer.BlackboardRegisterType socketType)

		if (il2cppMethodInfo != 3)

		    if (il2cppMethodInfo != 1)

		        Stunlock.Sequencer.SocketDefaultValue socketDefaultValue = Stunlock.Sequencer.BlackboardRegisterTypeMethods.BaseDefaultByType()
		        this. = constant4
		        return this
		    endif
            

		    Stunlock.Sequencer.SocketDefaultValue socketDefaultValue2 = Stunlock.Sequencer.SocketDefaultValue.op_Implicit()
		    this. = constant5
		    return this
		endif
        

		[instruction error - managed method being called is null]
		this. = constant8
		return this


