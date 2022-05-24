Type: Node_Float4


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Float4
	System.Void .ctor(System.String output, Unity.Mathematics.float4 value)

		base..ctor()
		this._OutputName = output
		this._Value = constant2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Float4
	System.Boolean IsNodeValid(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String _OutputName = this._OutputName

		System.Boolean boolean = blackboardBuilder.HasRegister(_OutputName) //(String guid)
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Float4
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
		Unity.Mathematics.float4 _Value = this._Value

		.Write<Unity.Mathematics.float4>()
		System.Int32 Position4 = graphWriter.<Position>k__BackingField
		 += Position4
		graphWriter.<Position>k__BackingField = Write
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Float4
	static System.Void Function(Stunlock.Sequencer.GraphReader& graphReader, Stunlock.Sequencer.Blackboard& blackboard)
		System.Int64 local2 = 1

		System.Int32 int32 = .Read<System.Int32>()
		graphReader.<Position>k__BackingField = local2

		Unity.Mathematics.float4 float4 = .Read<Unity.Mathematics.float4>()
		System.Int32 Position = graphReader.<Position>k__BackingField
		 += Position
		graphReader.<Position>k__BackingField = Read

		.WriteRegister<Unity.Mathematics.float4>()
		return


