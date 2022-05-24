Type: Node_Selector


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Selector
	System.Void .ctor(System.String input1, System.String input2, System.String input3, System.String output1)

		base..ctor()
		this._Input1Guid = input1
		this._Input2Guid = input2
		this._Input3Guid = input3
		this._Output1Guid = 0



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Selector
	System.Boolean IsNodeValid(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String _Input1Guid = this._Input1Guid

		System.Boolean boolean = blackboardBuilder.HasRegister(_Input1Guid) //(String guid)

		if (boolean != False)
		    System.String _Input2Guid = this._Input2Guid

		    System.Boolean boolean2 = blackboardBuilder.HasRegister(_Input2Guid) //(String guid)

		    if (boolean2 != False)
		        System.String _Input3Guid = this._Input3Guid

		        System.Boolean boolean3 = blackboardBuilder.HasRegister(_Input3Guid) //(String guid)

		        if (boolean3 != False)
		            System.String _Output1Guid = this._Output1Guid

		            System.Boolean boolean4 = blackboardBuilder.HasRegister(_Output1Guid) //(String guid)
		            return boolean4
		        endif
                
		        ulong local14 = 0
		        return local14
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Selector
	System.Void Convert(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder, Stunlock.Sequencer.GraphWriter& graphWriter)
		System.Int32 Position = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position) //(T value)
		System.Int32 Position2 = graphWriter.<Position>k__BackingField
		 += Position2
		graphWriter.<Position>k__BackingField = Write
		System.String _Output1Guid = this._Output1Guid

		Stunlock.Sequencer.BlackboardRegisterType registerType = blackboardBuilder.GetRegisterType(_Output1Guid) //(String guid)
		System.Int32 local10 = registerType.value__
		System.Int32 Position3 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position3) //(T value)
		System.Int32 Position4 = graphWriter.<Position>k__BackingField
		 += Position4
		graphWriter.<Position>k__BackingField = Write
		System.String _Input1Guid = this._Input1Guid

		System.Int32 registerIndex = blackboardBuilder.GetRegisterIndex(_Input1Guid) //(String guid)
		local10 = registerIndex
		System.Int32 Position5 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position5) //(T value)
		System.Int32 Position6 = graphWriter.<Position>k__BackingField
		 += Position6
		graphWriter.<Position>k__BackingField = Write
		System.String _Input2Guid = this._Input2Guid

		System.Int32 registerIndex2 = blackboardBuilder.GetRegisterIndex(_Input2Guid) //(String guid)
		local10 = registerIndex2
		System.Int32 Position7 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position7) //(T value)
		System.Int32 Position8 = graphWriter.<Position>k__BackingField
		 += Position8
		graphWriter.<Position>k__BackingField = Write
		System.String _Input3Guid = this._Input3Guid

		System.Int32 registerIndex3 = blackboardBuilder.GetRegisterIndex(_Input3Guid) //(String guid)
		local10 = registerIndex3
		System.Int32 Position9 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position9) //(T value)
		System.Int32 Position10 = graphWriter.<Position>k__BackingField
		 += Position10
		graphWriter.<Position>k__BackingField = Write
		System.String _Output1Guid2 = this._Output1Guid

		System.Int32 registerIndex4 = blackboardBuilder.GetRegisterIndex(_Output1Guid2) //(String guid)
		local10 = registerIndex4
		System.Int32 Position11 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position11) //(T value)
		System.Int32 Position12 = graphWriter.<Position>k__BackingField
		 += Position12
		graphWriter.<Position>k__BackingField = Write
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Selector
	static System.Void Function(Stunlock.Sequencer.GraphReader& graphReader, Stunlock.Sequencer.Blackboard& blackboard)
		System.Int32 Position = graphReader.<Position>k__BackingField

		System.Int32 int32 = .Read<System.Int32>()
		graphReader.<Position>k__BackingField = Position

		System.Int32 int322 = .Read<System.Int32>()
		graphReader.<Position>k__BackingField = Position

		System.Int32 int323 = .Read<System.Int32>()
		graphReader.<Position>k__BackingField = Position

		System.Int32 int324 = .Read<System.Int32>()
		graphReader.<Position>k__BackingField = Position

		System.Int32 int325 = .Read<System.Int32>()
		System.Int32 Position2 = graphReader.<Position>k__BackingField
		int325 += Position2
		graphReader.<Position>k__BackingField = int325

		System.Boolean boolean = Position.ReadRegister<System.Boolean>(int322) //(Int32 registerIndex)
		if (boolean == False) int323 = int324
		int322 = int323
		return


