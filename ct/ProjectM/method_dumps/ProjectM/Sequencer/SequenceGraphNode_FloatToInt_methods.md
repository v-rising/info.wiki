Type: SequenceGraphNode_FloatToInt


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_FloatToInt
	ProjectM.Sequencer.GraphFunction get_NodeType()
		return 28



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_FloatToInt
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

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_FloatToInt
	System.Void .ctor(UnityEngine.Vector2 position)

		base..ctor(position) //(Vector2 position)
		Stunlock.Sequencer.BlackboardRegisterType[] local3 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		local3[0] = 1
		System.Int32 1 = 1

		base.InitSockets(local3, 1) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_FloatToInt
	Stunlock.Sequencer.BlackboardRegisterType[] ValidSocketInTypes(System.Int32 index)
		Stunlock.Sequencer.BlackboardRegisterType[] local2 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		local2[0] = 1
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_FloatToInt
	System.Boolean CalculateInSocketTypes(Stunlock.Sequencer.BlackboardRegisterType newSocketType, System.Int32 index, System.Collections.Generic.List`1<System.String>& changedSockets)
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()
		changedSockets._items = list
		ulong local5 = 0
		return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_FloatToInt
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

		if ( == 5)
            goto INSN_183669805
        endif
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> _OutSockets2 = this._OutSockets

		if ( > 0)
            goto INSN_1836697E0
        endif
		ulong local9 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_1836697E0:
		T[] _items2 = _OutSockets2._items
		T local11 = _items2[0]
		  = .

		.Add(local11) //(T item)

		INSN_183669805:
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> _OutSockets3 = this._OutSockets

		if ( > 0)
            goto INSN_18366981B
        endif
		ulong local13 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_18366981B:
		T[] _items3 = _OutSockets3._items
		T local15 = _items3[0]
		local15. = 5
		System.Boolean local16 = "{il2cpp field on {'constant23' (constant value of type Cpp2IL.Core.Analysis.Il2CppClassIdentifier)}, offset 0x18}" > 0
		return local16
		throw new System.NullReferenceException()


