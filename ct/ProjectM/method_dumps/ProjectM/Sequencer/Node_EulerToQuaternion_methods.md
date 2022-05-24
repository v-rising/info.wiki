Type: Node_EulerToQuaternion


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_EulerToQuaternion
	System.Void .ctor(System.String input, System.String output, System.Boolean isDegrees)

		base..ctor()
		this._InputName = input
		this._OutputName = output
		this._IsDegrees = isDegrees
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_EulerToQuaternion
	System.Boolean IsNodeValid(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String _InputName = this._InputName

		System.Boolean boolean = blackboardBuilder.HasRegister(_InputName) //(String guid)

		if (boolean == False)
		    return boolean
		endif
        
		System.String _OutputName = this._OutputName

		System.Boolean boolean2 = blackboardBuilder.HasRegister(_OutputName) //(String guid)
		return boolean2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_EulerToQuaternion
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
		System.String _OutputName = this._OutputName

		System.Int32 registerIndex2 = blackboardBuilder.GetRegisterIndex(_OutputName) //(String guid)
		registerIndex = registerIndex2
		System.Int32 Position5 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position5) //(T value)
		graphWriter.<Position>k__BackingField = Position5

		.Write<System.Boolean>(Position5) //(T value)
		System.Int32 Position6 = graphWriter.<Position>k__BackingField
		 += Position6
		graphWriter.<Position>k__BackingField = Write
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_EulerToQuaternion
	static System.Void Function(Stunlock.Sequencer.GraphReader& graphReader, Stunlock.Sequencer.Blackboard& blackboard)
		System.Int32 Position = graphReader.<Position>k__BackingField

		System.Int32 int32 = .Read<System.Int32>()
		graphReader.<Position>k__BackingField = Position

		System.Int32 int322 = .Read<System.Int32>()
		System.Int32 Position2 = graphReader.<Position>k__BackingField
		int322 += Position2
		graphReader.<Position>k__BackingField = int322
		Position2 = int322

		Unity.Mathematics.float3 float3 = .ReadRegister<Unity.Mathematics.float3>()

		if (Position2 != 0)
		    System.Single single = float3.z
		else
		    System.Single single2 = float3.z
		endif
        

		.WriteRegister<Unity.Mathematics.quaternion>()
		return


