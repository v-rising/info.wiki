Type: Node_AxisAngleToQuaternion


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_AxisAngleToQuaternion
	System.Void .ctor(System.String inputAxis, System.String inputAngle, System.String output)

		base..ctor()
		this._InputNameAxis = inputAxis
		this._InputNameAngle = inputAngle
		this._OutputName = output



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_AxisAngleToQuaternion
	System.Boolean IsNodeValid(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String _InputNameAxis = this._InputNameAxis

		System.Boolean boolean = blackboardBuilder.HasRegister(_InputNameAxis) //(String guid)

		if (boolean != False)
		    System.String _InputNameAngle = this._InputNameAngle

		    System.Boolean boolean2 = blackboardBuilder.HasRegister(_InputNameAngle) //(String guid)

		    if (boolean2 != False)
		        System.String _OutputName = this._OutputName

		        System.Boolean boolean3 = blackboardBuilder.HasRegister(_OutputName) //(String guid)
		        return boolean3
		    endif
            
		    ulong local11 = 0
		    return local11
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_AxisAngleToQuaternion
	System.Void Convert(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder, Stunlock.Sequencer.GraphWriter& graphWriter)

		if (constant1 == 0)
		endif
        
		System.Int32 Position = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position) //(T value)
		System.Int32 Position2 = graphWriter.<Position>k__BackingField
		 += Position2
		graphWriter.<Position>k__BackingField = Write
		System.String _InputNameAxis = this._InputNameAxis

		System.Int32 registerIndex = blackboardBuilder.GetRegisterIndex(_InputNameAxis) //(String guid)
		System.Int32 Position3 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position3) //(T value)
		System.Int32 Position4 = graphWriter.<Position>k__BackingField
		 += Position4
		graphWriter.<Position>k__BackingField = Write
		System.String _InputNameAngle = this._InputNameAngle

		System.Int32 registerIndex2 = blackboardBuilder.GetRegisterIndex(_InputNameAngle) //(String guid)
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

	Declaring Type: ProjectM.Sequencer.Node_AxisAngleToQuaternion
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

		Unity.Mathematics.float3 float3 = .ReadRegister<Unity.Mathematics.float3>()
		System.Single single = float3.z

		System.Single single2 = .ReadRegister<System.Single>(int322) //(Int32 registerIndex)
		System.Single local18 = single2 * 0.5
		ulong local21 = 0
		int322 = int323

		.WriteRegister<Unity.Mathematics.quaternion>()
		return


