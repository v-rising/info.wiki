Type: Node_LifeTimeFromEntity


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_LifeTimeFromEntity
	System.Void .ctor(System.String input, System.String outputAge, System.String outputDuration)

		base..ctor()
		this._InputName = input
		this._OutputAge = outputAge
		this._OutputDuration = outputDuration



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_LifeTimeFromEntity
	System.Boolean IsNodeValid(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String _InputName = this._InputName

		System.Boolean boolean = blackboardBuilder.HasRegister(_InputName) //(String guid)

		if (boolean != False)
		    System.String _OutputAge = this._OutputAge

		    System.Boolean boolean2 = blackboardBuilder.HasRegister(_OutputAge) //(String guid)

		    if (boolean2 != False)
		        System.String _OutputDuration = this._OutputDuration

		        System.Boolean boolean3 = blackboardBuilder.HasRegister(_OutputDuration) //(String guid)
		        return boolean3
		    endif
            
		    ulong local11 = 0
		    return local11
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_LifeTimeFromEntity
	System.Void Convert(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder, Stunlock.Sequencer.GraphWriter& graphWriter)
		System.Int32 Position = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position) //(T value)
		System.Int32 Position2 = graphWriter.<Position>k__BackingField
		 += Position2
		graphWriter.<Position>k__BackingField = Write
		System.String _InputName = this._InputName

		System.Int32 registerIndex = blackboardBuilder.GetRegisterIndex(_InputName) //(String guid)
		System.Int32 Position3 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position3) //(T value)
		System.Int32 Position4 = graphWriter.<Position>k__BackingField
		 += Position4
		graphWriter.<Position>k__BackingField = Write
		System.String _OutputAge = this._OutputAge

		System.Int32 registerIndex2 = blackboardBuilder.GetRegisterIndex(_OutputAge) //(String guid)
		registerIndex = registerIndex2
		System.Int32 Position5 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position5) //(T value)
		System.Int32 Position6 = graphWriter.<Position>k__BackingField
		 += Position6
		graphWriter.<Position>k__BackingField = Write
		System.String _OutputDuration = this._OutputDuration

		System.Int32 registerIndex3 = blackboardBuilder.GetRegisterIndex(_OutputDuration) //(String guid)
		registerIndex = registerIndex3
		System.Int32 Position7 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position7) //(T value)
		System.Int32 Position8 = graphWriter.<Position>k__BackingField
		 += Position8
		graphWriter.<Position>k__BackingField = Write
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_LifeTimeFromEntity
	static System.Void Function(Stunlock.Sequencer.GraphReader& graphReader, Stunlock.Sequencer.Blackboard& blackboard, Unity.Entities.ComponentDataFromEntity`1<ProjectM.Age> getAge, Unity.Entities.ComponentDataFromEntity`1<ProjectM.LifeTime> getLifeTime)
		System.Int32 Position = graphReader.<Position>k__BackingField

		System.Int32 int32 = .Read<System.Int32>()
		graphReader.<Position>k__BackingField = Position

		System.Int32 int322 = .Read<System.Int32>()
		graphReader.<Position>k__BackingField = Position

		System.Int32 int323 = .Read<System.Int32>()
		System.Int32 Position2 = graphReader.<Position>k__BackingField
		int323 += Position2
		graphReader.<Position>k__BackingField = int323

		Unity.Entities.Entity entity = .ReadRegister<Unity.Entities.Entity>(int32) //(Int32 registerIndex)

		System.Boolean boolean = getLifeTime.HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    System.Boolean boolean2 = getAge.HasComponent(entity) //(Entity entity)

		    if (boolean2 != False)

		        ProjectM.Age item = getAge.Item
		        System.Int64 local19 = 1

		        .WriteRegister<System.Single>(int322, local19) //(Int32 registerIndex, T value)

		        ProjectM.LifeTime item2 = getLifeTime.Item
		        System.Int64 local22 = 1

		        .WriteRegister<System.Single>(int323, local22) //(Int32 registerIndex, T value)
		    endif
            
		    return


