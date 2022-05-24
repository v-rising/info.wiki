Type: SequenceGraphNode_Combine


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_Combine
	ProjectM.Sequencer.GraphFunction get_NodeType()
		return 21



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_Combine
	System.Void .ctor()
		ulong local1 = 0

		UnityEngine.Vector2 zero = UnityEngine.Vector2.zero

		base..ctor()
		Stunlock.Sequencer.BlackboardRegisterType[] local4 = new Stunlock.Sequencer.BlackboardRegisterType[4]

		local4 = new Stunlock.Sequencer.BlackboardRegisterType[] {1, 1, 1, 1}
		System.Int32 3 = 3

		base.InitSockets(local4, 3) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_Combine
	System.Void .ctor(UnityEngine.Vector2 position)

		base..ctor(position) //(Vector2 position)
		Stunlock.Sequencer.BlackboardRegisterType[] local3 = new Stunlock.Sequencer.BlackboardRegisterType[4]

		local3 = new Stunlock.Sequencer.BlackboardRegisterType[] {1, 1, 1, 1}
		System.Int32 3 = 3

		base.InitSockets(local3, 3) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_Combine
	Stunlock.Sequencer.BlackboardRegisterType[] ValidSocketInTypes(System.Int32 index)
		Stunlock.Sequencer.BlackboardRegisterType[] local2 = new Stunlock.Sequencer.BlackboardRegisterType[2]
		local2[0] = 1
		local2[0] = 5
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_Combine
	System.Boolean CalculateOutSocketTypes(Stunlock.Sequencer.BlackboardRegisterType[] socketTypes, System.Collections.Generic.List`1<System.String>& changedSockets)
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()
		changedSockets._items = list
		Stunlock.Sequencer.BlackboardRegisterType local4 = socketTypes[0]

		if (local4 == 1)
		    ulong local5 = 0

		    this.SetOutSocket()
		    System.Int32 1 = 1
		    System.Int32 3 = 3

		    this.SetOutSocket()
		    System.Int32 4 = 4
		else

		    if (local4 == 5)
		        ulong local7 = 0

		        this.SetOutSocket()
		        System.Int32 1 = 1
		        System.Int32 7 = 7

		        this.SetOutSocket()
		        System.Int32 8 = 8
		    endif
            

		    this.SetOutSocket()
		endif
        
		System.Boolean local9 = "{il2cpp field on {'constant24' (constant value of type Cpp2IL.Core.Analysis.Il2CppClassIdentifier)}, offset 0x18}" > 0
		return local9
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_Combine
	System.Void SetOutSocket(System.Int32 index, Stunlock.Sequencer.BlackboardRegisterType newType, System.Collections.Generic.List`1<System.String> changedSockets)
		System.Int32 local4 = newType.value__
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> _OutSockets = this._OutSockets
		ulong local6 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = _OutSockets._items
		 local8 = _items[]

		if (local8.Length != local4)
		    System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> _OutSockets2 = this._OutSockets
		    ulong local10 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items2 = _OutSockets2._items
		     local12 = _items2[]
		      = .

		    changedSockets.Add()
		    System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> _OutSockets3 = this._OutSockets
		    ulong local14 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items3 = _OutSockets3._items
		     local16 = _items3[]
		    local16. = local4
		endif
        
		return
		throw new System.NullReferenceException()


