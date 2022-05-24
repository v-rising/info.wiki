Type: SequenceGraphNode_Split


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_Split
	ProjectM.Sequencer.GraphFunction get_NodeType()
		return 20



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_Split
	System.Void .ctor()
		ulong local1 = 0

		UnityEngine.Vector2 zero = UnityEngine.Vector2.zero

		if (constant1 == 0)
		endif
        

		base..ctor()
		Stunlock.Sequencer.BlackboardRegisterType[] local4 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		local4[0] = 4
		System.Int32 4 = 4

		base.InitSockets(local4, 4) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_Split
	System.Void .ctor(UnityEngine.Vector2 position)

		if (constant1 == 0)
		endif
        

		base..ctor(position) //(Vector2 position)
		Stunlock.Sequencer.BlackboardRegisterType[] local3 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		local3[0] = 4
		System.Int32 4 = 4

		base.InitSockets(local3, 4) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_Split
	Stunlock.Sequencer.BlackboardRegisterType[] ValidSocketInTypes(System.Int32 index)
		Stunlock.Sequencer.BlackboardRegisterType[] local2 = new Stunlock.Sequencer.BlackboardRegisterType[6]

		local2 = new Stunlock.Sequencer.BlackboardRegisterType[] {2, 3, 4, 6, 7, 8}
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_Split
	System.Boolean CalculateOutSocketTypes(Stunlock.Sequencer.BlackboardRegisterType[] socketTypes, System.Collections.Generic.List`1<System.String>& changedSockets)
		ulong local4 = 0
		ulong local5 = 0
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()
		changedSockets._items = list
		Stunlock.Sequencer.BlackboardRegisterType local7 = socketTypes[0]

		if (list <= 2)
		    System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> _OutSockets = this._OutSockets

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)

		        if ( != 1)
		              = local4.

		            .Add()
		        endif
                
		        local4. = 1
		    endif
            
		    local5 += 1

		    .Dispose()

		    if (constant29 != 0)
                goto INSN_184CCCC57
            endif

		    if (local5 == 0)
                goto INSN_184CCCB7F
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 191)
                goto INSN_184CCCB7F
            endif
		    System.Boolean local13 = "{il2cpp field on -1, offset 0x18}" > 0
		    return local13
		endif
        

		if (list > 2)
            goto INSN_184CCCB4C
        endif

		INSN_184CCCB7F:
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> _OutSockets2 = this._OutSockets

		System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_184CCCBFE
        endif

		if ( == 5)
            goto INSN_184CCCBF5
        endif
		  = local4.

		.Add()

		INSN_184CCCBF5:
		local4. = 5

		INSN_184CCCBFE:

		.Dispose()

		if (constant54 != 0)
            goto INSN_184CCCC73
        endif
		throw new System.NullReferenceException()

		INSN_184CCCC57:

		INSN_184CCCC73:


