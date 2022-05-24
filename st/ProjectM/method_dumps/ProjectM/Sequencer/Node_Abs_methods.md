Type: Node_Abs


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Abs
	System.Void .ctor(System.String output, System.String input)

		base..ctor()
		this._OutputName = output
		this._InputName = input



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Abs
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

	Declaring Type: ProjectM.Sequencer.Node_Abs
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

	Declaring Type: ProjectM.Sequencer.Node_Abs
	static System.Void Function(Stunlock.Sequencer.GraphReader& graphReader, Stunlock.Sequencer.Blackboard& blackboard)
		System.Int32 Position = graphReader.<Position>k__BackingField

		System.Int32 int32 = .Read<System.Int32>()
		System.Int32 local6 = int32 - 1
		graphReader.<Position>k__BackingField = Position

		System.Int32 int322 = .Read<System.Int32>()
		graphReader.<Position>k__BackingField = Position

		System.Int32 int323 = .Read<System.Int32>()
		System.Int32 Position2 = graphReader.<Position>k__BackingField
		int323 += Position2
		graphReader.<Position>k__BackingField = int323

		if (local6 <= 12)
		    Position = local6
		    int323 += constant29

		    System.Single single = .ReadRegister<System.Single>(int322) //(Int32 registerIndex)
		    System.Int64 local15 = 1
		    int322 = int323

		    .WriteRegister<System.Single>(int322, local15) //(Int32 registerIndex, T value)

		    Unity.Mathematics.float2 float2 = .ReadRegister<Unity.Mathematics.float2>(int322) //(Int32 registerIndex)
		    int322 = int323

		    .WriteRegister<Unity.Mathematics.float2>()

		    Unity.Mathematics.float3 float3 = .ReadRegister<Unity.Mathematics.float3>()

		    .WriteRegister<Unity.Mathematics.float3>()

		    Unity.Mathematics.float4 float4 = .ReadRegister<Unity.Mathematics.float4>()

		    .WriteRegister<Unity.Mathematics.float4>()

		    System.Int32 int324 = .ReadRegister<System.Int32>(int322) //(Int32 registerIndex)
		    System.Int64 local36 = 1
		    int322 = int323

		    .WriteRegister<System.Int32>(int322, local36) //(Int32 registerIndex, T value)

		    Unity.Mathematics.int2 int2 = .ReadRegister<Unity.Mathematics.int2>(int322) //(Int32 registerIndex)
		    System.Int32 local40 = int2.x
		    System.Int32 local41 = int2.x
		    if (local40 <= int2) System.Int32 local42 = int2.x
		    if (local41 <= int2) System.Int32 local44 = int2.x

		    .WriteRegister<Unity.Mathematics.int2>()
		    System.Int64 local46 = 1

		    Unity.Mathematics.int3 int3 = .ReadRegister<Unity.Mathematics.int3>()
		    System.Int32 int325 = int3.z

		    .WriteRegister<Unity.Mathematics.int3>()
		    System.Int64 local53 = 1

		    Unity.Mathematics.int4 int4 = .ReadRegister<Unity.Mathematics.int4>()
		    if (int322 <= int4) System.Int32 local57 = int4.x

		    System.Double double = .ReadRegister<System.Double>(int322) //(Int32 registerIndex)
		    System.Int64 local61 = 1
		    int322 = int323

		    .WriteRegister<System.Double>(int322, local61) //(Int32 registerIndex, T value)
		endif
        
		return
		int323 += 157
		int323 += 120
		int323 += 190
		Position += Position
		int323 += 190
		Position += Position
		int323 += 190
		Position += Position
		int323 += 190
		Position += Position
		int323 += 102
		Position += Position


