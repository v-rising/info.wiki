Type: SequenceGraphNode_Lerp


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_Lerp
	ProjectM.CurveInstance get_Curve()
		ProjectM.CurveInstance _Curve = this._Curve
		return _Curve



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_Lerp
	System.Void set_Curve(ProjectM.CurveInstance value)
		this._Curve = value



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_Lerp
	ProjectM.Sequencer.GraphFunction get_NodeType()
		return 16



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_Lerp
	System.Void .ctor()
		ulong local1 = 0

		UnityEngine.Vector2 zero = UnityEngine.Vector2.zero

		base..ctor()
		Stunlock.Sequencer.BlackboardRegisterType[] local4 = new Stunlock.Sequencer.BlackboardRegisterType[3]

		local4 = new Stunlock.Sequencer.BlackboardRegisterType[] {1, 1, 1}
		System.Int32 1 = 1

		base.InitSockets(local4, 1) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_Lerp
	System.Void .ctor(UnityEngine.Vector2 position)

		base..ctor(position) //(Vector2 position)
		Stunlock.Sequencer.BlackboardRegisterType[] local3 = new Stunlock.Sequencer.BlackboardRegisterType[3]

		local3 = new Stunlock.Sequencer.BlackboardRegisterType[] {1, 1, 1}
		System.Int32 1 = 1

		base.InitSockets(local3, 1) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_Lerp
	Stunlock.Sequencer.BlackboardRegisterType[] ValidSocketInTypes(System.Int32 index)
		Stunlock.Sequencer.BlackboardRegisterType[] local2 = new Stunlock.Sequencer.BlackboardRegisterType[1]
		local2[0] = 1
		return local2
		Stunlock.Sequencer.BlackboardRegisterType[] local3 = new Stunlock.Sequencer.BlackboardRegisterType[4]

		local3 = new Stunlock.Sequencer.BlackboardRegisterType[] {1, 2, 3, 4}
		return local3
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_Lerp
	System.Boolean CalculateInSocketTypes(Stunlock.Sequencer.BlackboardRegisterType newSocketType, System.Int32 index, System.Collections.Generic.List`1<System.String>& changedSockets)
		System.Int32 local4 = newSocketType.value__
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()
		changedSockets._items = list
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket> _InSockets = this._InSockets
		ulong local7 = 0
		System.Int32 32 = 32

		while (local7 < )
		    ulong local8 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = _InSockets._items
		     local10 = _items[]

		    if (local7 < 2)

		        if (local10.Length != local4)
		              = .

		            .Add(list) //(T item)
		        endif
                

		        local10.set_SocketType()
		        System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket> _InSockets2 = this._InSockets

		        _InSockets2.set_Item()
		    endif
            
		    System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket> _InSockets3 = this._InSockets
		    local7 += 1
		     += 8
		endwhile
        
		System.Boolean local14 = "{il2cpp field on {'constant23' (constant value of type Cpp2IL.Core.Analysis.Il2CppClassIdentifier)}, offset 0x18}" > 0
		return local14
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_Lerp
	System.Boolean CalculateOutSocketTypes(Stunlock.Sequencer.BlackboardRegisterType[] socketTypes, System.Collections.Generic.List`1<System.String>& changedSockets)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		Stunlock.Sequencer.BlackboardRegisterType local5 = socketTypes[0]
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()
		changedSockets._items = list
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> _OutSockets = this._OutSockets

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    if ( != local5)
		          = local3.

		        .Add()
		    endif
            
		    local3. = local5
		endif
        

		.Dispose()

		if (local11 != 0)
            goto INSN_184CC9306
        endif
		System.Boolean local12 =  > 0
		return local12
		throw new System.NullReferenceException()

		INSN_184CC9306:


