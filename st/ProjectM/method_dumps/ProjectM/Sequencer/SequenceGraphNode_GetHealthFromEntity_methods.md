Type: SequenceGraphNode_GetHealthFromEntity


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_GetHealthFromEntity
	ProjectM.Sequencer.GraphFunction get_NodeType()
		return 31



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_GetHealthFromEntity
	System.Void .ctor()
		ulong local1 = 0

		UnityEngine.Vector2 zero = UnityEngine.Vector2.zero

		base..ctor()
		Stunlock.Sequencer.BlackboardRegisterType[] local4 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		local4[0] = 10
		System.Int32 3 = 3

		base.InitSockets(local4, 3) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_GetHealthFromEntity
	System.Void .ctor(UnityEngine.Vector2 position)

		base..ctor(position) //(Vector2 position)
		Stunlock.Sequencer.BlackboardRegisterType[] local3 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		local3[0] = 10
		System.Int32 3 = 3

		base.InitSockets(local3, 3) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_GetHealthFromEntity
	Stunlock.Sequencer.BlackboardRegisterType[] ValidSocketInTypes(System.Int32 index)
		Stunlock.Sequencer.BlackboardRegisterType[] local2 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		local2[0] = 10
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_GetHealthFromEntity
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

		if ( == 1)
            goto INSN_184CC6D4F
        endif
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> _OutSockets2 = this._OutSockets

		if ( > 0)
            goto INSN_184CC6CF0
        endif
		ulong local9 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_184CC6CF0:
		T[] _items2 = _OutSockets2._items
		T local11 = _items2[0]
		  = .

		.Add(local11) //(T item)
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> _OutSockets3 = this._OutSockets

		if ( > 0)
            goto INSN_184CC6D37
        endif
		ulong local13 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_184CC6D37:
		T[] _items3 = _OutSockets3._items
		T local15 = _items3[0]
		local15. = 1

		INSN_184CC6D4F:
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> _OutSockets4 = this._OutSockets

		if ( > 1)
            goto INSN_184CC6D69
        endif
		ulong local17 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_184CC6D69:
		T[] _items4 = _OutSockets4._items
		T local19 = _items4[1]

		if ( == 1)
            goto INSN_184CC6DFC
        endif
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> _OutSockets5 = this._OutSockets

		if ( > 1)
            goto INSN_184CC6D9D
        endif
		ulong local21 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_184CC6D9D:
		T[] _items5 = _OutSockets5._items
		T local23 = _items5[1]
		  = .

		.Add(local23) //(T item)
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> _OutSockets6 = this._OutSockets

		if ( > 1)
            goto INSN_184CC6DE4
        endif
		ulong local25 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_184CC6DE4:
		T[] _items6 = _OutSockets6._items
		T local27 = _items6[1]
		local27. = 1

		INSN_184CC6DFC:
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> _OutSockets7 = this._OutSockets

		if ( > 2)
            goto INSN_184CC6E16
        endif
		ulong local29 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_184CC6E16:
		T[] _items7 = _OutSockets7._items
		T local31 = _items7[2]

		if ( == 11)
            goto INSN_184CC6E99
        endif
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> _OutSockets8 = this._OutSockets

		if ( > 2)
            goto INSN_184CC6E4A
        endif
		ulong local33 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_184CC6E4A:
		T[] _items8 = _OutSockets8._items
		T local35 = _items8[2]
		  = .

		.Add(local35) //(T item)
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> _OutSockets9 = this._OutSockets

		if ( > 2)
            goto INSN_184CC6E85
        endif
		ulong local37 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_184CC6E85:
		T[] _items9 = _OutSockets9._items
		T local39 = _items9[2]
		local39. = 11

		INSN_184CC6E99:
		System.Boolean local40 = "{il2cpp field on {'constant49' (constant value of type Cpp2IL.Core.Analysis.Il2CppClassIdentifier)}, offset 0x18}" > 0
		return local40
		throw new System.NullReferenceException()


