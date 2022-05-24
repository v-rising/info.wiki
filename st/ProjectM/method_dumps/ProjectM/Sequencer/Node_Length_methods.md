Type: Node_Length


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Length
	System.Void .ctor(System.String output, System.String input)

		base..ctor()
		this._OutputName = output
		this._InputName = input



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Length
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

	Declaring Type: ProjectM.Sequencer.Node_Length
	System.Void Convert(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder, Stunlock.Sequencer.GraphWriter& graphWriter)
		System.Int32 Position = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position) //(T value)
		System.Int32 Position2 = graphWriter.<Position>k__BackingField
		 += Position2
		graphWriter.<Position>k__BackingField = Write
		System.String _InputName = this._InputName

		Stunlock.Sequencer.BlackboardRegisterType registerType = blackboardBuilder.GetRegisterType(_InputName) //(String guid)
		System.Int32 local10 = registerType.value__
		System.Int32 Position3 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position3) //(T value)
		System.Int32 Position4 = graphWriter.<Position>k__BackingField
		 += Position4
		graphWriter.<Position>k__BackingField = Write
		System.String _InputName2 = this._InputName

		System.Int32 registerIndex = blackboardBuilder.GetRegisterIndex(_InputName2) //(String guid)
		local10 = registerIndex
		System.Int32 Position5 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position5) //(T value)
		System.Int32 Position6 = graphWriter.<Position>k__BackingField
		 += Position6
		graphWriter.<Position>k__BackingField = Write
		System.String _OutputName = this._OutputName

		System.Int32 registerIndex2 = blackboardBuilder.GetRegisterIndex(_OutputName) //(String guid)
		local10 = registerIndex2
		System.Int32 Position7 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position7) //(T value)
		System.Int32 Position8 = graphWriter.<Position>k__BackingField
		 += Position8
		graphWriter.<Position>k__BackingField = Write
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Length
	static System.Void Function(Stunlock.Sequencer.GraphReader& graphReader, Stunlock.Sequencer.Blackboard& blackboard)
		System.Int32 Position = graphReader.<Position>k__BackingField

		System.Int32 int32 = .Read<System.Int32>()
		graphReader.<Position>k__BackingField = Position

		System.Int32 int322 = .Read<System.Int32>()
		graphReader.<Position>k__BackingField = Position

		System.Int32 int323 = .Read<System.Int32>()
		System.Int32 Position2 = graphReader.<Position>k__BackingField
		int323 += Position2
		int32 += 18446744073709551614
		graphReader.<Position>k__BackingField = int323

		if (int32 <= 6)
		    Position = int32
		    int323 += constant18

		    Unity.Mathematics.float2 float2 = .ReadRegister<Unity.Mathematics.float2>(int322) //(Int32 registerIndex)

		    System.Single single = Unity.Mathematics.math.length(float2) //(float2 x)

		    Unity.Mathematics.float3 float3 = .ReadRegister<Unity.Mathematics.float3>()

		    System.Single single2 = Unity.Mathematics.math.length()

		    Unity.Mathematics.float4 float4 = .ReadRegister<Unity.Mathematics.float4>()

		    Unity.Mathematics.int2 int2 = .ReadRegister<Unity.Mathematics.int2>(int322) //(Int32 registerIndex)

		    System.Single single3 = Unity.Mathematics.math.length()

		    Unity.Mathematics.int3 int3 = .ReadRegister<Unity.Mathematics.int3>()
		    System.Int32 int324 = int3.z

		    System.Single single4 = Unity.Mathematics.math.length()

		    Unity.Mathematics.int4 int4 = .ReadRegister<Unity.Mathematics.int4>()

		    System.Single single5 = Unity.Mathematics.math.length()
		    System.Int64 local40 = 1

		    .WriteRegister<System.Single>(int323, local40) //(Int32 registerIndex, T value)
		endif
        
		return

		if (int32 != 6)
		    int323 += 230
		    int323 += 138
		    int323 += 23
		    int323 += 92
		    int323 += 223
		    int323 += 204


