Type: Node_Int3


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Int3
	System.Void .ctor(System.String output, Unity.Mathematics.int3 value)

		base..ctor()
		this._OutputName = output
		System.Int32 int32 = value.z
		this._Value.z = int32
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Int3
	System.Boolean IsNodeValid(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String _OutputName = this._OutputName

		System.Boolean boolean = blackboardBuilder.HasRegister(_OutputName) //(String guid)
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Int3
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
		System.Int32 int32 = this._Value.z

		.Write<Unity.Mathematics.int3>()
		System.Int32 Position4 = graphWriter.<Position>k__BackingField
		 += Position4
		graphWriter.<Position>k__BackingField = Write
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Int3
	static System.Void Function(Stunlock.Sequencer.GraphReader& graphReader, Stunlock.Sequencer.Blackboard& blackboard)
		System.Int64 local2 = 1

		System.Int32 int32 = .Read<System.Int32>()
		graphReader.<Position>k__BackingField = local2

		Unity.Mathematics.int3 int3 = .Read<Unity.Mathematics.int3>()
		System.Int32 Position = graphReader.<Position>k__BackingField
		System.Int32 int322 = int3.z
		 += Position
		graphReader.<Position>k__BackingField = Read

		.WriteRegister<Unity.Mathematics.int3>()
		return


