Type: Node_RotateVector


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_RotateVector
	System.Void .ctor(System.String inputQuaternion, System.String inputVector, System.String output)

		base..ctor()
		this._InputQuaternionName = inputQuaternion
		this._InputVectorName = inputVector
		this._OutputName = output



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_RotateVector
	System.Boolean IsNodeValid(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String _InputQuaternionName = this._InputQuaternionName

		System.Boolean boolean = blackboardBuilder.HasRegister(_InputQuaternionName) //(String guid)

		if (boolean != False)
		    System.String _InputVectorName = this._InputVectorName

		    System.Boolean boolean2 = blackboardBuilder.HasRegister(_InputVectorName) //(String guid)

		    if (boolean2 != False)
		        System.String _OutputName = this._OutputName

		        System.Boolean boolean3 = blackboardBuilder.HasRegister(_OutputName) //(String guid)
		        return boolean3
		    endif
            
		    ulong local11 = 0
		    return local11
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_RotateVector
	System.Void Convert(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder, Stunlock.Sequencer.GraphWriter& graphWriter)
		System.Int32 Position = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position) //(T value)
		System.Int32 Position2 = graphWriter.<Position>k__BackingField
		 += Position2
		graphWriter.<Position>k__BackingField = Write
		System.String _InputQuaternionName = this._InputQuaternionName

		System.Int32 registerIndex = blackboardBuilder.GetRegisterIndex(_InputQuaternionName) //(String guid)
		System.Int32 Position3 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position3) //(T value)
		System.Int32 Position4 = graphWriter.<Position>k__BackingField
		 += Position4
		graphWriter.<Position>k__BackingField = Write
		System.String _InputVectorName = this._InputVectorName

		System.Int32 registerIndex2 = blackboardBuilder.GetRegisterIndex(_InputVectorName) //(String guid)
		registerIndex = registerIndex2
		System.Int32 Position5 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position5) //(T value)
		System.Int32 Position6 = graphWriter.<Position>k__BackingField
		 += Position6
		graphWriter.<Position>k__BackingField = Write
		System.String _OutputName = this._OutputName

		System.Int32 registerIndex3 = blackboardBuilder.GetRegisterIndex(_OutputName) //(String guid)
		registerIndex = registerIndex3
		System.Int32 Position7 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position7) //(T value)
		System.Int32 Position8 = graphWriter.<Position>k__BackingField
		 += Position8
		graphWriter.<Position>k__BackingField = Write
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_RotateVector
	static System.Void Function(Stunlock.Sequencer.GraphReader& graphReader, Stunlock.Sequencer.Blackboard& blackboard)
		System.Int32 Position = graphReader.<Position>k__BackingField

		System.Int32 int32 = .Read<System.Int32>()
		graphReader.<Position>k__BackingField = Position

		System.Int32 int322 = .Read<System.Int32>()
		graphReader.<Position>k__BackingField = Position

		System.Int32 int323 = .Read<System.Int32>()
		System.Int32 Position2 = graphReader.<Position>k__BackingField
		int323 += Position2
		graphReader.<Position>k__BackingField = int323

		Unity.Mathematics.quaternion quaternion = .ReadRegister<Unity.Mathematics.quaternion>()
		int32 = int322

		Unity.Mathematics.float3 float3 = .ReadRegister<Unity.Mathematics.float3>()
		System.Single single = float3.z
		  =  * .
		  =  * .
		  =  * .
		  =  * .

		.WriteRegister<Unity.Mathematics.float3>()
		return


