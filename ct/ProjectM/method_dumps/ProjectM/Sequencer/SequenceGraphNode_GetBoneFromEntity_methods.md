Type: SequenceGraphNode_GetBoneFromEntity


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_GetBoneFromEntity
	Stunlock.Sequencer.HybridBoneEnum get_Bone()
		Stunlock.Sequencer.HybridBoneEnum _Bone = this._Bone
		return _Bone



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_GetBoneFromEntity
	System.Void set_Bone(Stunlock.Sequencer.HybridBoneEnum value)
		this._Bone = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_GetBoneFromEntity
	ProjectM.Sequencer.GraphFunction get_NodeType()
		return 35



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_GetBoneFromEntity
	System.Void .ctor()
		ulong local1 = 0

		UnityEngine.Vector2 zero = UnityEngine.Vector2.zero

		base..ctor()
		Stunlock.Sequencer.BlackboardRegisterType[] local4 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		local4[0] = 10
		System.Int32 2 = 2

		base.InitSockets(local4, 2) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_GetBoneFromEntity
	System.Void .ctor(UnityEngine.Vector2 position)

		base..ctor(position) //(Vector2 position)
		Stunlock.Sequencer.BlackboardRegisterType[] local3 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		local3[0] = 10
		System.Int32 2 = 2

		base.InitSockets(local3, 2) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_GetBoneFromEntity
	Stunlock.Sequencer.BlackboardRegisterType[] ValidSocketInTypes(System.Int32 index)
		Stunlock.Sequencer.BlackboardRegisterType[] local2 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		local2[0] = 10
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_GetBoneFromEntity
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
            goto INSN_18366A2FD
        endif
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> _OutSockets2 = this._OutSockets

		if ( > 0)
            goto INSN_18366A2D0
        endif
		ulong local9 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_18366A2D0:
		T[] _items2 = _OutSockets2._items
		T local11 = _items2[0]
		  = .

		.Add(local11) //(T item)

		INSN_18366A2FD:
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> _OutSockets3 = this._OutSockets

		if ( > 0)
            goto INSN_18366A317
        endif
		ulong local13 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_18366A317:
		T[] _items3 = _OutSockets3._items
		T local15 = _items3[0]
		local15. = 3
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> _OutSockets4 = this._OutSockets

		if ( > 1)
            goto INSN_18366A349
        endif
		ulong local17 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_18366A349:
		T[] _items4 = _OutSockets4._items
		T local19 = _items4[1]

		if ( == 9)
            goto INSN_18366A3A2
        endif
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> _OutSockets5 = this._OutSockets

		if ( > 1)
            goto INSN_18366A37D
        endif
		ulong local21 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_18366A37D:
		T[] _items5 = _OutSockets5._items
		T local23 = _items5[1]
		  = .

		.Add(local23) //(T item)

		INSN_18366A3A2:
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> _OutSockets6 = this._OutSockets

		if ( > 1)
            goto INSN_18366A3B8
        endif
		ulong local25 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_18366A3B8:
		T[] _items6 = _OutSockets6._items
		T local27 = _items6[1]
		local27. = 9
		System.Boolean local28 = "{il2cpp field on {'constant36' (constant value of type Cpp2IL.Core.Analysis.Il2CppClassIdentifier)}, offset 0x18}" > 0
		return local28
		throw new System.NullReferenceException()


