Type: SequenceGraphNode_XOR


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_XOR
	ProjectM.Sequencer.GraphFunction get_NodeType()
		return 50



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_XOR
	System.String get_DisplayName()
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket> _InSockets = this._InSockets

		if ( <= 0)
		    ulong local2 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		endif
        
		T[] _items = _InSockets._items
		T local4 = _items[0]

		if ( != 11)
            goto INSN_183672499
        endif
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket> _InSockets2 = this._InSockets

		if ( > 1)
            goto INSN_18367245C
        endif
		ulong local6 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_18367245C:
		T[] _items2 = _InSockets2._items
		T local8 = _items2[1]

		if ( != 11)
            goto INSN_183672499
        endif

		System.String displayName = base.DisplayName

		System.String string = System.String.Concat("Boolean ", displayName) //(String str0, String str1)
		return string

		INSN_183672499:

		if ( > 0)
            goto INSN_1836724B3
        endif
		ulong local13 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_1836724B3:
		T[] _items3 = _InSockets2._items
		T local15 = _items3[0]

		if ( != 5)
            goto INSN_183672515
        endif

		if ( > 0)
            goto INSN_1836724DC
        endif
		ulong local16 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_1836724DC:
		T[] _items4 = _InSockets2._items
		T local18 = _items4[0]

		if ( != 5)
            goto INSN_183672515
        endif

		System.String displayName2 = .DisplayName

		System.String string2 = System.String.Concat("Bitwise ", displayName2) //(String str0, String str1)
		return string2

		INSN_183672515:

		System.String displayName3 = .DisplayName
		return displayName3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_XOR
	System.Void .ctor()
		ulong local1 = 0

		UnityEngine.Vector2 zero = UnityEngine.Vector2.zero

		base..ctor()
		Stunlock.Sequencer.BlackboardRegisterType[] local4 = new Stunlock.Sequencer.BlackboardRegisterType[2]
		local4[0] = 11
		local4[0] = 11
		System.Int32 1 = 1

		base.InitSockets(local4, 1) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_XOR
	System.Void .ctor(UnityEngine.Vector2 position)

		base..ctor(position) //(Vector2 position)
		Stunlock.Sequencer.BlackboardRegisterType[] local3 = new Stunlock.Sequencer.BlackboardRegisterType[2]
		local3[0] = 11
		local3[0] = 11
		System.Int32 1 = 1

		base.InitSockets(local3, 1) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_XOR
	Stunlock.Sequencer.BlackboardRegisterType[] ValidSocketInTypes(System.Int32 index)
		Stunlock.Sequencer.BlackboardRegisterType[] local2 = new Stunlock.Sequencer.BlackboardRegisterType[2]
		local2[0] = 11
		local2[0] = 5
		return local2
		throw new System.NullReferenceException()


