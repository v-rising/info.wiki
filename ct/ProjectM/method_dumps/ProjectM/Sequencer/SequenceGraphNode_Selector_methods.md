Type: SequenceGraphNode_Selector


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_Selector
	ProjectM.Sequencer.GraphFunction get_NodeType()
		return 46



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_Selector
	System.Void .ctor()
		ulong local1 = 0

		UnityEngine.Vector2 zero = UnityEngine.Vector2.zero

		base..ctor()
		Stunlock.Sequencer.BlackboardRegisterType[] local4 = new Stunlock.Sequencer.BlackboardRegisterType[3]

		local4 = new Stunlock.Sequencer.BlackboardRegisterType[] {11, 1, 1}
		System.Int32 1 = 1

		base.InitSockets(local4, 1) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_Selector
	System.Void .ctor(UnityEngine.Vector2 position)

		base..ctor(position) //(Vector2 position)
		Stunlock.Sequencer.BlackboardRegisterType[] local3 = new Stunlock.Sequencer.BlackboardRegisterType[3]

		local3 = new Stunlock.Sequencer.BlackboardRegisterType[] {11, 1, 1}
		System.Int32 1 = 1

		base.InitSockets(local3, 1) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_Selector
	Stunlock.Sequencer.BlackboardRegisterType[] ValidSocketInTypes(System.Int32 index)

		if (index != 0)
		    Stunlock.Sequencer.BlackboardRegisterType[] local2 = new Stunlock.Sequencer.BlackboardRegisterType[12]

		    local2 = new Stunlock.Sequencer.BlackboardRegisterType[] {1, 2, 3, 4, 5, 6, 7, 8, 9, 11, 10, 13}
		    return local2
		endif
        
		Stunlock.Sequencer.BlackboardRegisterType[] local4 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		local4[0] = 11
		return local4
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_Selector
	System.Boolean CalculateInSocketTypes(Stunlock.Sequencer.BlackboardRegisterType newSocketType, System.Int32 index, System.Collections.Generic.List`1<System.String>& changedSockets)
		System.Int32 local4 = newSocketType.value__
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()
		changedSockets._items = list

		if (index == 0)
		    System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket> _InSockets = this._InSockets

		    if ( <= index)
		        ulong local7 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    endif
            
		    T[] _items = _InSockets._items
		    T local9 = _items[0]
		else

		    if (index != 1)

		        if (index == 2)
		        endif
                
		        System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket> _InSockets2 = this._InSockets

		        if ( <= 1)
		            ulong local11 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        endif
                
		        T[] _items2 = _InSockets2._items
		        T local13 = _items2[1]

		        if ( == local4)
                    goto INSN_183670260
                endif
		          = .

		        .Add(list) //(T item)

		        local13.set_SocketType()

		        Stunlock.Sequencer.SocketDefaultValue defaultValueByType = .GetDefaultValueByType()
		        local13. = constant24

		        INSN_183670260:
		        System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket> _InSockets3 = this._InSockets

		        if ( > 2)
                    goto INSN_18367027A
                endif
		        ulong local18 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_18367027A:
		        T[] _items3 = _InSockets3._items
		        T local20 = _items3[2]
		    endif
            

		    if ( == local4)
                goto INSN_1836702E3
            endif
		      = .

		    .Add(this) //(T item)

		    local20.set_SocketType()

		    Stunlock.Sequencer.SocketDefaultValue defaultValueByType2 = .GetDefaultValueByType()
		    local20. = constant35
		endif
        
		System.Boolean local24 = "{il2cpp field on {'constant36' (constant value of type Cpp2IL.Core.Analysis.Il2CppClassIdentifier)}, offset 0x18}" > 0
		return local24
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_Selector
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
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket> _InSockets = this._InSockets
		  = .

		if ( > 1)
            goto INSN_18367040C
        endif
		ulong local9 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_18367040C:
		T[] _items2 = _InSockets._items
		T local11 = _items2[1]

		if ( == null)
            goto INSN_183670460
        endif
		  = .

		.Add(list) //(T item)
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket> _InSockets2 = this._InSockets

		if ( > 1)
            goto INSN_18367044D
        endif
		ulong local13 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_18367044D:
		T[] _items3 = _InSockets2._items
		T local15 = _items3[1]
		  = .
		local7. = _items3

		INSN_183670460:
		System.Boolean local16 = "{il2cpp field on {'constant23' (constant value of type Cpp2IL.Core.Analysis.Il2CppClassIdentifier)}, offset 0x18}" > 0
		return local16
		throw new System.NullReferenceException()


