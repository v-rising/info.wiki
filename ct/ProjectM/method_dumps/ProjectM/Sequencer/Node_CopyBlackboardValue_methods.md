Type: Node_CopyBlackboardValue


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_CopyBlackboardValue
	System.Void .ctor(System.String input, System.String output, Stunlock.Sequencer.BlackboardRegisterType registerType)
		System.Int32 local4 = registerType.value__

		base..ctor()
		this._InputGuid = input
		this._OutputGuid = output
		this._RegisterType = local4
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_CopyBlackboardValue
	System.Boolean IsNodeValid(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String _InputGuid = this._InputGuid

		System.Boolean boolean = blackboardBuilder.HasRegister(_InputGuid) //(String guid)

		if (boolean == False)
		    return boolean
		endif
        
		System.String _OutputGuid = this._OutputGuid

		System.Boolean boolean2 = blackboardBuilder.HasRegister(_OutputGuid) //(String guid)
		return boolean2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_CopyBlackboardValue
	System.Void Convert(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder, Stunlock.Sequencer.GraphWriter& graphWriter)
		System.Int32 Position = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position) //(T value)
		graphWriter.<Position>k__BackingField = Position

		.Write<System.Int32>(Position) //(T value)
		System.Int32 Position2 = graphWriter.<Position>k__BackingField
		 += Position2
		graphWriter.<Position>k__BackingField = Write
		System.String _InputGuid = this._InputGuid

		System.Int32 registerIndex = blackboardBuilder.GetRegisterIndex(_InputGuid) //(String guid)
		System.Int32 Position3 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position3) //(T value)
		System.Int32 Position4 = graphWriter.<Position>k__BackingField
		 += Position4
		graphWriter.<Position>k__BackingField = Write
		System.String _OutputGuid = this._OutputGuid

		System.Int32 registerIndex2 = blackboardBuilder.GetRegisterIndex(_OutputGuid) //(String guid)
		registerIndex = registerIndex2
		System.Int32 Position5 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position5) //(T value)
		System.Int32 Position6 = graphWriter.<Position>k__BackingField
		 += Position6
		graphWriter.<Position>k__BackingField = Write
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_CopyBlackboardValue
	static System.Void Function(Stunlock.Sequencer.GraphReader& graphReader, Stunlock.Sequencer.Blackboard& blackboard)
		System.Int32 Position = graphReader.<Position>k__BackingField

		System.Int32 int32 = .Read<System.Int32>()
		graphReader.<Position>k__BackingField = Position

		System.Int32 int322 = .Read<System.Int32>()
		graphReader.<Position>k__BackingField = Position

		System.Int32 int323 = .Read<System.Int32>()
		System.Int32 Position2 = graphReader.<Position>k__BackingField
		int323 += Position2
		Position = int322
		graphReader.<Position>k__BackingField = int323
		return


