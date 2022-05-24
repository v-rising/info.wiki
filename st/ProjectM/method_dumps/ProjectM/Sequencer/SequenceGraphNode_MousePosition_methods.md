Type: SequenceGraphNode_MousePosition


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_MousePosition
	ProjectM.Sequencer.GraphFunction get_NodeType()
		return 8



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_MousePosition
	System.Void .ctor()
		ulong local1 = 0

		UnityEngine.Vector2 zero = UnityEngine.Vector2.zero

		this..ctor(zero) //(Vector2 position)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_MousePosition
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
		    local3. = 3
		endif
        

		.Dispose()

		if (local13 != 0)
            goto INSN_184CCA703
        endif
		return
		throw new System.NullReferenceException()

		INSN_184CCA703:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_MousePosition
	Stunlock.Sequencer.BlackboardRegisterType[] ValidSocketInTypes(System.Int32 index)



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_MousePosition
	System.Boolean CalculateOutSocketTypes(Stunlock.Sequencer.BlackboardRegisterType[] socketTypes, System.Collections.Generic.List`1<System.String>& changedSockets)
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()
		changedSockets._items = list
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> _OutSockets = this._OutSockets

		if ( <= 0)
		    ulong local5 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		endif
        
		T[] _items = _OutSockets._items
		T local7 = _items[0]

		if ( == 3)
            goto INSN_184CCA4E5
        endif
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> _OutSockets2 = this._OutSockets

		if ( > 0)
            goto INSN_184CCA4C0
        endif
		ulong local9 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_184CCA4C0:
		T[] _items2 = _OutSockets2._items
		T local11 = _items2[0]
		  = .

		.Add(local11) //(T item)

		INSN_184CCA4E5:
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> _OutSockets3 = this._OutSockets

		if ( > 0)
            goto INSN_184CCA4FB
        endif
		ulong local13 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_184CCA4FB:
		T[] _items3 = _OutSockets3._items
		T local15 = _items3[0]
		local15. = 3
		System.Boolean local16 = "{il2cpp field on {'constant23' (constant value of type Cpp2IL.Core.Analysis.Il2CppClassIdentifier)}, offset 0x18}" > 0
		return local16
		throw new System.NullReferenceException()


