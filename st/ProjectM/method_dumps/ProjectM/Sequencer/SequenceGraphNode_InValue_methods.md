Type: SequenceGraphNode_InValue


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_InValue
	ProjectM.Sequencer.GraphFunction get_NodeType()
		return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_InValue
	System.String get_TopbarClass()
		return "topbar-invalue"



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_InValue
	System.String get_ValueName()
		System.String _ValueName = this._ValueName
		return _ValueName



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_InValue
	System.Void set_ValueName(System.String value)
		this._ValueName = value



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_InValue
	Stunlock.Sequencer.BlackboardRegisterType get_ValueType()
		Stunlock.Sequencer.BlackboardRegisterType _ValueType = this._ValueType
		return _ValueType



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_InValue
	System.Void set_ValueType(Stunlock.Sequencer.BlackboardRegisterType value)
		this._ValueType = value

		this.UpdateOutSockets()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_InValue
	System.Void .ctor()
		ulong local1 = 0

		UnityEngine.Vector2 zero = UnityEngine.Vector2.zero

		base..ctor()
		ulong local4 = 0
		Stunlock.Sequencer.BlackboardRegisterType[] local5 = new Stunlock.Sequencer.BlackboardRegisterType[local4]
		System.Int32 1 = 1

		base.InitSockets(local5, 1) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		this._ValueType = 1

		this.UpdateOutSockets()
		this._ValueName = "Input"



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_InValue
	System.Void .ctor(UnityEngine.Vector2 position)

		base..ctor(position) //(Vector2 position)
		ulong local3 = 0
		Stunlock.Sequencer.BlackboardRegisterType[] local4 = new Stunlock.Sequencer.BlackboardRegisterType[local3]
		System.Int32 1 = 1

		base.InitSockets(local4, 1) //(BlackboardRegisterType[] inTypes, Int32 outSize)
		this._ValueType = 1

		this.UpdateOutSockets()
		this._ValueName = "Input"



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_InValue
	Stunlock.Sequencer.BlackboardRegisterType[] ValidSocketInTypes(System.Int32 index)



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphNode_InValue
	System.Void UpdateOutSockets()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket> _OutSockets = this._OutSockets

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    Stunlock.Sequencer.BlackboardRegisterType _ValueType = this._ValueType
		    local2. = _ValueType
		endif
        

		.Dispose()

		if (local9 != 0)
            goto INSN_184CC8230
        endif
		return
		throw new System.NullReferenceException()

		INSN_184CC8230:


