Type: SequenceGraphNode_DebugValue


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_DebugValue
	ProjectM.Sequencer.GraphFunction get_NodeType()
		return 3



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_DebugValue
	System.String get_TopbarClass()
		return "topbar-debugvalue"



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_DebugValue
	System.Boolean CalculateOutSocketTypes(Stunlock.Sequencer.BlackboardRegisterType[] socketTypes, System.Collections.Generic.List`1<System.String>& changedSockets)

		if (socketTypes != 0)
		    System.Int32 length = socketTypes.Length

		    if (length != 0)
		        Stunlock.Sequencer.BlackboardRegisterType local4 = socketTypes[0]
		        this._ValueType = local4
		    endif
            

		    System.Boolean boolean = base.CalculateOutSocketTypes(socketTypes, changedSockets) //(BlackboardRegisterType[] socketTypes, List`1& changedSockets)
		    return boolean
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_DebugValue
	System.String get_ValueName()
		System.String _ValueName = this._ValueName
		return _ValueName



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_DebugValue
	System.Void set_ValueName(System.String value)
		this._ValueName = value



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_DebugValue
	Stunlock.Sequencer.BlackboardRegisterType get_ValueType()
		Stunlock.Sequencer.BlackboardRegisterType _ValueType = this._ValueType
		return _ValueType



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_DebugValue
	System.Void set_ValueType(Stunlock.Sequencer.BlackboardRegisterType value)
		this._ValueType = value

		this.UpdateInSockets()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_DebugValue
	System.Void UpdateInSockets()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket> _InSockets = this._InSockets

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    Stunlock.Sequencer.BlackboardRegisterType _ValueType = this._ValueType

		    local2.SocketType = _ValueType
		endif
        

		.Dispose()

		if (local10 != 0)
            goto INSN_184CC4205
        endif
		return
		throw new System.NullReferenceException()

		INSN_184CC4205:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_DebugValue
	System.Void .ctor()
		ulong local1 = 0

		UnityEngine.Vector2 zero = UnityEngine.Vector2.zero

		base..ctor()
		Stunlock.Sequencer.BlackboardRegisterType[] local4 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		local4[0] = 1
		ulong local6 = 0

		base.InitSockets(local4, local6) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		this._ValueType = 1

		this.UpdateInSockets()
		this._ValueName = "Debug"
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_DebugValue
	System.Void .ctor(UnityEngine.Vector2 position)

		base..ctor(position) //(Vector2 position)
		Stunlock.Sequencer.BlackboardRegisterType[] local3 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		local3[0] = 1
		ulong local5 = 0

		base.InitSockets(local3, local5) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		this._ValueType = 1

		this.UpdateInSockets()
		this._ValueName = "Debug"
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_DebugValue
	Stunlock.Sequencer.BlackboardRegisterType[] ValidSocketInTypes(System.Int32 index)
		Stunlock.Sequencer.BlackboardRegisterType[] local2 = new Stunlock.Sequencer.BlackboardRegisterType[11]

		local2 = new Stunlock.Sequencer.BlackboardRegisterType[] {1, 2, 3, 4, 5, 6, 7, 8, 11, 9, 13}
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_DebugValue
	System.Boolean HasInput()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket> _InSockets = this._InSockets

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    System.Boolean hasConnection = local1.HasConnection

		    if (hasConnection != False)
		        local3 += 1
		    else
		        local3 += 1
		    endif
            

		    .Dispose()

		    if (constant17 != 0)
                goto INSN_184CC40E8
            endif

		    if (local3 == 0)
                goto INSN_184CC40C8
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 59)
                goto INSN_184CC40C8
            endif
		    return local2

		    INSN_184CC40C8:
		    ulong local13 = 0
		    return local13
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_184CC40E8:


