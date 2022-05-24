Type: SequenceGraphNode_NOT


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_NOT
	ProjectM.Sequencer.GraphFunction get_NodeType()
		return 47



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_NOT
	System.String get_DisplayName()
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket> _InSockets = this._InSockets

		if ( <= 0)
		    ulong local2 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		endif
        
		T[] _items = _InSockets._items
		T local4 = _items[0]

		if ( == 11)
            goto INSN_184CCAEE0
        endif
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket> _InSockets2 = this._InSockets

		if ( > 0)
            goto INSN_184CCAEA4
        endif
		ulong local6 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_184CCAEA4:
		T[] _items2 = _InSockets2._items
		T local8 = _items2[0]
		  = .

		System.String displayName = base.DisplayName

		if (_InSockets2 != 5)
            goto INSN_184CCAED5
        endif

		System.String string = System.String.Concat("Bitwise ", displayName) //(String str0, String str1)

		INSN_184CCAED5:
		return string

		INSN_184CCAEE0:

		System.String displayName2 = base.DisplayName

		System.String string2 = System.String.Concat("Boolean ", displayName2) //(String str0, String str1)
		return string2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_NOT
	System.Void .ctor()
		ulong local1 = 0

		UnityEngine.Vector2 zero = UnityEngine.Vector2.zero

		base..ctor()
		Stunlock.Sequencer.BlackboardRegisterType[] local4 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		local4[0] = 11
		System.Int32 1 = 1

		base.InitSockets(local4, 1) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_NOT
	System.Void .ctor(UnityEngine.Vector2 position)

		base..ctor(position) //(Vector2 position)
		Stunlock.Sequencer.BlackboardRegisterType[] local3 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		local3[0] = 11
		System.Int32 1 = 1

		base.InitSockets(local3, 1) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_NOT
	Stunlock.Sequencer.BlackboardRegisterType[] ValidSocketInTypes(System.Int32 index)
		Stunlock.Sequencer.BlackboardRegisterType[] local2 = new Stunlock.Sequencer.BlackboardRegisterType[2]
		local2[0] = 11
		local2[0] = 5
		return local2
		throw new System.NullReferenceException()


