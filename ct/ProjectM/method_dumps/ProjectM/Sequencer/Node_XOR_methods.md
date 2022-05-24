Type: Node_XOR


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_XOR
	System.Void .ctor(System.String output, System.String input1, System.String input2)

		base..ctor()
		this._OutputName = output
		this._Input1Name = input1
		this._Input2Name = input2



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_XOR
	System.Boolean IsNodeValid(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String _OutputName = this._OutputName

		System.Boolean boolean = blackboardBuilder.HasRegister(_OutputName) //(String guid)

		if (boolean != False)
		    System.String _Input1Name = this._Input1Name

		    System.Boolean boolean2 = blackboardBuilder.HasRegister(_Input1Name) //(String guid)

		    if (boolean2 != False)
		        System.String _Input2Name = this._Input2Name

		        System.Boolean boolean3 = blackboardBuilder.HasRegister(_Input2Name) //(String guid)
		        return boolean3
		    endif
            
		    ulong local11 = 0
		    return local11
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_XOR
	System.Void Convert(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder, Stunlock.Sequencer.GraphWriter& graphWriter)
		System.Int32 Position = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position) //(T value)
		System.Int32 Position2 = graphWriter.<Position>k__BackingField
		 += Position2
		graphWriter.<Position>k__BackingField = Write
		System.String _Input1Name = this._Input1Name

		Stunlock.Sequencer.BlackboardRegisterType registerType = blackboardBuilder.GetRegisterType(_Input1Name) //(String guid)
		System.Int32 local10 = registerType.value__
		System.Int32 Position3 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position3) //(T value)
		System.Int32 Position4 = graphWriter.<Position>k__BackingField
		 += Position4
		graphWriter.<Position>k__BackingField = Write
		System.String _Input1Name2 = this._Input1Name

		System.Int32 registerIndex = blackboardBuilder.GetRegisterIndex(_Input1Name2) //(String guid)
		local10 = registerIndex
		System.Int32 Position5 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position5) //(T value)
		System.Int32 Position6 = graphWriter.<Position>k__BackingField
		 += Position6
		graphWriter.<Position>k__BackingField = Write
		System.String _Input2Name = this._Input2Name

		System.Int32 registerIndex2 = blackboardBuilder.GetRegisterIndex(_Input2Name) //(String guid)
		local10 = registerIndex2
		System.Int32 Position7 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position7) //(T value)
		System.Int32 Position8 = graphWriter.<Position>k__BackingField
		 += Position8
		graphWriter.<Position>k__BackingField = Write
		System.String _OutputName = this._OutputName

		System.Int32 registerIndex3 = blackboardBuilder.GetRegisterIndex(_OutputName) //(String guid)
		local10 = registerIndex3
		System.Int32 Position9 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position9) //(T value)
		System.Int32 Position10 = graphWriter.<Position>k__BackingField
		 += Position10
		graphWriter.<Position>k__BackingField = Write
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_XOR
	static System.Void Function(Stunlock.Sequencer.GraphReader& graphReader, Stunlock.Sequencer.Blackboard& blackboard)
		System.Int32 Position = graphReader.<Position>k__BackingField

		System.Int32 int32 = .Read<System.Int32>()
		graphReader.<Position>k__BackingField = Position

		System.Int32 int322 = .Read<System.Int32>()
		graphReader.<Position>k__BackingField = Position

		System.Int32 int323 = .Read<System.Int32>()
		graphReader.<Position>k__BackingField = Position
		System.Int64 local12 = 1

		System.Int32 int324 = .Read<System.Int32>()
		System.Int32 Position2 = graphReader.<Position>k__BackingField
		int324 += Position2
		graphReader.<Position>k__BackingField = int324

		if (int32 == 5)

		    System.Int32 int325 = .ReadRegister<System.Int32>(int322) //(Int32 registerIndex)
		    Position2 = int325

		    System.Int32 int326 = .ReadRegister<System.Int32>(int323) //(Int32 registerIndex)

		    .WriteRegister<System.Int32>(int324, local12) //(Int32 registerIndex, T value)
		else

		    if (int32 == 11)

		        System.Boolean boolean = .ReadRegister<System.Boolean>(int322) //(Int32 registerIndex)

		        System.Boolean boolean2 = .ReadRegister<System.Boolean>(int323) //(Int32 registerIndex)
		        System.Boolean local20 = boolean2 != boolean

		        .WriteRegister<System.Boolean>()
		    endif
            
		    return
		endif
        
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor()


