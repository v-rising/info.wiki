Type: Node_Multiply


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Multiply
	System.Void .ctor(System.String output, System.String input1, System.String input2)

		base..ctor()
		this._OutputName = output
		this._Input1Name = input1
		this._Input2Name = input2



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Multiply
	System.Boolean IsNodeValid(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String _Input1Name = this._Input1Name

		System.Boolean boolean = blackboardBuilder.HasRegister(_Input1Name) //(String guid)

		if (boolean != False)
		    System.String _Input2Name = this._Input2Name

		    System.Boolean boolean2 = blackboardBuilder.HasRegister(_Input2Name) //(String guid)

		    if (boolean2 != False)
		        System.String _OutputName = this._OutputName

		        System.Boolean boolean3 = blackboardBuilder.HasRegister(_OutputName) //(String guid)
		        return boolean3
		    endif
            
		    ulong local11 = 0
		    return local11
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Multiply
	System.Void Convert(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder, Stunlock.Sequencer.GraphWriter& graphWriter)
		System.Int32 Position = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position) //(T value)
		System.Int32 Position2 = graphWriter.<Position>k__BackingField
		 += Position2
		graphWriter.<Position>k__BackingField = Write
		System.String _Input1Name = this._Input1Name

		Stunlock.Sequencer.BlackboardRegisterType registerType = blackboardBuilder.GetRegisterType(_Input1Name) //(String guid)
		System.Int32 local10 = registerType.value__
		System.Int32 Position3 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position3) //(T value)
		System.Int32 Position4 = graphWriter.<Position>k__BackingField
		 += Position4
		graphWriter.<Position>k__BackingField = Write
		System.String _Input1Name2 = this._Input1Name

		System.Int32 registerIndex = blackboardBuilder.GetRegisterIndex(_Input1Name2) //(String guid)
		local10 = registerIndex
		System.Int32 Position5 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position5) //(T value)
		System.Int32 Position6 = graphWriter.<Position>k__BackingField
		 += Position6
		graphWriter.<Position>k__BackingField = Write
		System.String _Input2Name = this._Input2Name

		System.Int32 registerIndex2 = blackboardBuilder.GetRegisterIndex(_Input2Name) //(String guid)
		local10 = registerIndex2
		System.Int32 Position7 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position7) //(T value)
		System.Int32 Position8 = graphWriter.<Position>k__BackingField
		 += Position8
		graphWriter.<Position>k__BackingField = Write
		System.String _OutputName = this._OutputName

		System.Int32 registerIndex3 = blackboardBuilder.GetRegisterIndex(_OutputName) //(String guid)
		local10 = registerIndex3
		System.Int32 Position9 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position9) //(T value)
		System.Int32 Position10 = graphWriter.<Position>k__BackingField
		 += Position10
		graphWriter.<Position>k__BackingField = Write
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Multiply
	static System.Void Function(Stunlock.Sequencer.GraphReader& graphReader, Stunlock.Sequencer.Blackboard& blackboard)
		System.Int32 Position = graphReader.<Position>k__BackingField

		System.Int32 int32 = .Read<System.Int32>()
		System.Int32 local6 = int32 - 1
		graphReader.<Position>k__BackingField = Position

		System.Int32 int322 = .Read<System.Int32>()
		graphReader.<Position>k__BackingField = Position

		System.Int32 int323 = .Read<System.Int32>()
		System.Int32 Position2 = graphReader.<Position>k__BackingField
		graphReader.<Position>k__BackingField = Position

		System.Int32 int324 = .Read<System.Int32>()
		  = int324.
		int324 += Position2
		Position. = int324

		if (local6 <= 12)
		    Position = local6
		    int324 += constant29

		    System.Single single = .ReadRegister<System.Single>(int322) //(Int32 registerIndex)

		    System.Single single2 = .ReadRegister<System.Single>(int323) //(Int32 registerIndex)
		    int323 = int322

		    Unity.Mathematics.float2 float2 = .ReadRegister<Unity.Mathematics.float2>(int323) //(Int32 registerIndex)

		    Unity.Mathematics.float2 float22 = .ReadRegister<Unity.Mathematics.float2>(int323) //(Int32 registerIndex)
		      = single2 * .
		      = single2 * .

		    Unity.Mathematics.float3 float3 = .ReadRegister<Unity.Mathematics.float3>()
		    int322 = int323

		    Unity.Mathematics.float3 float32 = .ReadRegister<Unity.Mathematics.float3>()
		      = single2 * .
		    single2 = single
		    System.Int64 local31 = 1

		    .WriteRegister<System.Single>(int324, local31) //(Int32 registerIndex, T value)
		    return

		    Unity.Mathematics.float4 float4 = .ReadRegister<Unity.Mathematics.float4>()
		    int322 = int323

		    Unity.Mathematics.float4 float42 = .ReadRegister<Unity.Mathematics.float4>()

		    System.Int32 int325 = .ReadRegister<System.Int32>(int322) //(Int32 registerIndex)
		    Position2 = int325

		    System.Int32 int326 = .ReadRegister<System.Int32>(int323) //(Int32 registerIndex)
		    System.Int64 local43 = 1
		    System.Int32 local44 = int326 * Position2

		    .WriteRegister<System.Int32>(int324, local43) //(Int32 registerIndex, T value)

		    Unity.Mathematics.int2 int2 = .ReadRegister<Unity.Mathematics.int2>(int322) //(Int32 registerIndex)

		    Unity.Mathematics.int2 int22 = .ReadRegister<Unity.Mathematics.int2>(int323) //(Int32 registerIndex)
		    System.Int64 local50 = 1
		    Unity.Mathematics.int2 local51 = int22 * int2
		    Unity.Mathematics.int2 local52 = int2 * int22
		    local51 += local52

		    .WriteRegister<System.Int32>(int324, local50) //(Int32 registerIndex, T value)

		    Unity.Mathematics.int3 int3 = .ReadRegister<Unity.Mathematics.int3>()
		    System.Int64 local57 = 1
		    int322 = int323
		    System.Int32 int327 = int3.z

		    Unity.Mathematics.int3 int32 = .ReadRegister<Unity.Mathematics.int3>()
		    System.Int64 local61 = 1
		    local57 += int327
		    local57 += WriteRegister

		    .WriteRegister<System.Int32>(int324, local61) //(Int32 registerIndex, T value)

		    Unity.Mathematics.int4 int4 = .ReadRegister<Unity.Mathematics.int4>()
		    int322 = int323

		    Unity.Mathematics.int4 int42 = .ReadRegister<Unity.Mathematics.int4>()
		    System.Int64 local70 = 1
		    int322 += constant74
		    int322 += WriteRegister
		    int322 += constant74

		    .WriteRegister<System.Int32>(int324, local70) //(Int32 registerIndex, T value)

		    Unity.Mathematics.quaternion quaternion = .ReadRegister<Unity.Mathematics.quaternion>()
		    int322 = int323

		    Unity.Mathematics.quaternion quaternion2 = .ReadRegister<Unity.Mathematics.quaternion>()

		    Unity.Mathematics.quaternion quaternion3 = Unity.Mathematics.math.mul()

		    .WriteRegister<Unity.Mathematics.quaternion>()

		    System.Double double = .ReadRegister<System.Double>(int322) //(Int32 registerIndex)

		    System.Double double2 = .ReadRegister<System.Double>(int323) //(Int32 registerIndex)
		    System.Int64 local85 = 1
		    int323 = int324

		    .WriteRegister<System.Double>(int323, local85) //(Int32 registerIndex, T value)
		endif
        
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor()


