Type: Node_HealthFromEntity


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_HealthFromEntity
	System.Void .ctor(System.String input, System.String output1, System.String output2, System.String output3)

		base..ctor()
		this._InputName = input
		this._OutputName1 = output1
		this._OutputName2 = output2
		this._OutputName3 = 0



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_HealthFromEntity
	System.Boolean IsNodeValid(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String _InputName = this._InputName

		System.Boolean boolean = blackboardBuilder.HasRegister(_InputName) //(String guid)

		if (boolean != False)
		    System.String _OutputName1 = this._OutputName1

		    System.Boolean boolean2 = blackboardBuilder.HasRegister(_OutputName1) //(String guid)

		    if (boolean2 != False)
		        System.String _OutputName2 = this._OutputName2

		        System.Boolean boolean3 = blackboardBuilder.HasRegister(_OutputName2) //(String guid)

		        if (boolean3 != False)
		            System.String _OutputName3 = this._OutputName3

		            System.Boolean boolean4 = blackboardBuilder.HasRegister(_OutputName3) //(String guid)
		            return boolean4
		        endif
                
		        ulong local14 = 0
		        return local14
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_HealthFromEntity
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
		System.String _OutputName1 = this._OutputName1

		System.Int32 registerIndex2 = blackboardBuilder.GetRegisterIndex(_OutputName1) //(String guid)
		registerIndex = registerIndex2
		System.Int32 Position5 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position5) //(T value)
		System.Int32 Position6 = graphWriter.<Position>k__BackingField
		 += Position6
		graphWriter.<Position>k__BackingField = Write
		System.String _OutputName2 = this._OutputName2

		System.Int32 registerIndex3 = blackboardBuilder.GetRegisterIndex(_OutputName2) //(String guid)
		registerIndex = registerIndex3
		System.Int32 Position7 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position7) //(T value)
		System.Int32 Position8 = graphWriter.<Position>k__BackingField
		 += Position8
		graphWriter.<Position>k__BackingField = Write
		System.String _OutputName3 = this._OutputName3

		System.Int32 registerIndex4 = blackboardBuilder.GetRegisterIndex(_OutputName3) //(String guid)
		registerIndex = registerIndex4
		System.Int32 Position9 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position9) //(T value)
		System.Int32 Position10 = graphWriter.<Position>k__BackingField
		 += Position10
		graphWriter.<Position>k__BackingField = Write
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_HealthFromEntity
	static System.Void Function(Stunlock.Sequencer.GraphReader& graphReader, Stunlock.Sequencer.Blackboard& blackboard, Unity.Entities.ComponentDataFromEntity`1<ProjectM.Health> getHealth)
		System.Int32 Position = graphReader.<Position>k__BackingField

		System.Int32 int32 = .Read<System.Int32>()
		graphReader.<Position>k__BackingField = Position

		System.Int32 int322 = .Read<System.Int32>()
		graphReader.<Position>k__BackingField = Position

		System.Int32 int323 = .Read<System.Int32>()
		graphReader.<Position>k__BackingField = Position

		System.Int32 int324 = .Read<System.Int32>()
		System.Int32 Position2 = graphReader.<Position>k__BackingField
		int324 += Position2
		graphReader.<Position>k__BackingField = int324

		Unity.Entities.Entity entity = .ReadRegister<Unity.Entities.Entity>(int32) //(Int32 registerIndex)

		System.Boolean boolean = getHealth.HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		      = .

		    [instruction error - managed method being called is null]
		    System.Int64 local21 = 1

		    .WriteRegister<System.Single>(int322, local21) //(Int32 registerIndex, T value)
		    System.Int64 local23 = 1
		    int322 = int323

		    .WriteRegister<System.Single>(int322, local23) //(Int32 registerIndex, T value)
		    System.Int64 local25 = 1

		    .WriteRegister<System.Boolean>(int324, local25) //(Int32 registerIndex, T value)
		endif
        
		return


