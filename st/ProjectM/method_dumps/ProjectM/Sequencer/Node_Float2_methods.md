Type: Node_Float2


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Float2
	System.Void .ctor(System.String output, Unity.Mathematics.float2 value)

		base..ctor()
		this._OutputName = output
		this._Value = value
		this._Value.y = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Float2
	System.Boolean IsNodeValid(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String _OutputName = this._OutputName

		System.Boolean boolean = blackboardBuilder.HasRegister(_OutputName) //(String guid)
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Float2
	System.Void Convert(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder, Stunlock.Sequencer.GraphWriter& graphWriter)
		System.Int32 Position = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position) //(T value)
		System.Int32 Position2 = graphWriter.<Position>k__BackingField
		 += Position2
		graphWriter.<Position>k__BackingField = Write
		System.String _OutputName = this._OutputName

		System.Int32 registerIndex = blackboardBuilder.GetRegisterIndex(_OutputName) //(String guid)
		System.Int32 Position3 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position3) //(T value)
		graphWriter.<Position>k__BackingField = Position3

		.Write<Unity.Mathematics.float2>()
		System.Int32 Position4 = graphWriter.<Position>k__BackingField
		 += Position4
		graphWriter.<Position>k__BackingField = Write
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Float2
	static System.Void Function(Stunlock.Sequencer.GraphReader& graphReader, Stunlock.Sequencer.Blackboard& blackboard)
		System.Int32 Position = graphReader.<Position>k__BackingField

		System.Int32 int32 = .Read<System.Int32>()
		graphReader.<Position>k__BackingField = Position

		Unity.Mathematics.float2 float2 = .Read<Unity.Mathematics.float2>()
		System.Int32 Position2 = graphReader.<Position>k__BackingField
		 += Position2
		Position = int32
		graphReader.<Position>k__BackingField = Read

		.WriteRegister<Unity.Mathematics.float2>()
		return


