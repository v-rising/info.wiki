Type: Node_MousePosition


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_MousePosition
	System.Void .ctor(System.String output)

		base..ctor()
		this._OutputName = output



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_MousePosition
	System.Boolean IsNodeValid(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String _OutputName = this._OutputName

		System.Boolean boolean = blackboardBuilder.HasRegister(_OutputName) //(String guid)
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_MousePosition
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
		System.Int32 Position4 = graphWriter.<Position>k__BackingField
		 += Position4
		graphWriter.<Position>k__BackingField = Write
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_MousePosition
	static System.Void Function(Stunlock.Sequencer.GraphReader& graphReader, Stunlock.Sequencer.Blackboard& blackboard, Unity.Entities.Entity localCharacterEntity)

		System.Int32 int32 = .Read<System.Int32>()
		System.Int32 Position = graphReader.<Position>k__BackingField
		int32 += Position
		graphReader.<Position>k__BackingField = int32

		.WriteRegister<Unity.Entities.Entity>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_MousePosition
	static System.Void Function(Stunlock.Sequencer.GraphReader& graphReader, Stunlock.Sequencer.Blackboard& blackboard, Unity.Mathematics.float3 mousePosition)

		System.Int32 int32 = .Read<System.Int32>()
		System.Int32 Position = graphReader.<Position>k__BackingField
		System.Single single = mousePosition.z
		int32 += Position
		graphReader.<Position>k__BackingField = int32
		local4 = int32

		.WriteRegister<Unity.Mathematics.float3>()
		return


