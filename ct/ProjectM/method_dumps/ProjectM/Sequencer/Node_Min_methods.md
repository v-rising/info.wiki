Type: Node_Min


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Min
	System.Void .ctor(System.String output, System.String input1, System.String input2)

		base..ctor()
		this._OutputName = output
		this._Input1Name = input1
		this._Input2Name = input2



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Min
	System.Boolean IsNodeValid(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String _OutputName = this._OutputName

		System.Boolean boolean = blackboardBuilder.HasRegister(_OutputName) //(String guid)

		if (boolean != False)
		    System.String _Input1Name = this._Input1Name

		    System.Boolean boolean2 = blackboardBuilder.HasRegister(_Input1Name) //(String guid)

		    if (boolean2 != False)
		        System.String _Input2Name = this._Input2Name

		        System.Boolean boolean3 = blackboardBuilder.HasRegister(_Input2Name) //(String guid)
		        return boolean3
		    endif
            
		    ulong local11 = 0
		    return local11
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Min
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

	Declaring Type: ProjectM.Sequencer.Node_Min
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
		    int324 += constant33

		    System.Single single = .ReadRegister<System.Single>(int322) //(Int32 registerIndex)

		    System.Single single2 = .ReadRegister<System.Single>(int323) //(Int32 registerIndex)
		    single2 = single

		    System.Single single3 = Unity.Mathematics.math.min(single2, single2) //(Single x, Single y)
		    System.Int64 local21 = 1
		    int323 = int324

		    .WriteRegister<System.Single>(int323, local21) //(Int32 registerIndex, T value)
		    int323 = int322

		    Unity.Mathematics.float2 float2 = .ReadRegister<Unity.Mathematics.float2>(int323) //(Int32 registerIndex)

		    Unity.Mathematics.float2 float22 = .ReadRegister<Unity.Mathematics.float2>(int323) //(Int32 registerIndex)

		    [instruction error - managed method being called is null]

		    if (float22 == 0)

		        if ( > single3)
		        endif
                
		    endif
            
		    single3 = single

		    [instruction error - managed method being called is null]

		    if (float22 != 0)
                goto INSN_18364E6E9
            endif

		    if (single <= single3)
                goto INSN_18364E6EC
            endif

		    INSN_18364E6E9:
		    single = single3

		    INSN_18364E6EC:

		    .WriteRegister<Unity.Mathematics.float2>()
		    return

		    Unity.Mathematics.float3 float3 = .ReadRegister<Unity.Mathematics.float3>()
		    int322 = int323

		    Unity.Mathematics.float3 float32 = .ReadRegister<Unity.Mathematics.float3>()
		    System.Single single4 = float32.z

		    [instruction error - managed method being called is null]

		    if (single4 != 0)
                goto INSN_18364E7C3
            endif

		    if (constant48 <= constant50)
                goto INSN_18364E7C7
            endif

		    INSN_18364E7C3:

		    INSN_18364E7C7:

		    [instruction error - managed method being called is null]

		    if (single4 != 0)
                goto INSN_18364E7E4
            endif

		    if (constant50 <= constant50)
                goto INSN_18364E7E7
            endif

		    INSN_18364E7E4:

		    INSN_18364E7E7:

		    [instruction error - managed method being called is null]

		    if (single4 != 0)
                goto INSN_18364E804
            endif

		    if (constant49 <= constant49)
                goto INSN_18364E807
            endif

		    INSN_18364E804:

		    INSN_18364E807:

		    Unity.Mathematics.float4 float4 = .ReadRegister<Unity.Mathematics.float4>()
		    int322 = int323

		    Unity.Mathematics.float4 float42 = .ReadRegister<Unity.Mathematics.float4>()

		    [instruction error - managed method being called is null]

		    if (float42 != 0)
                goto INSN_18364E8AB
            endif

		    if (constant64 <= constant62)
                goto INSN_18364E8AE
            endif

		    INSN_18364E8AB:

		    INSN_18364E8AE:

		    [instruction error - managed method being called is null]

		    if (float42 != 0)
                goto INSN_18364E8CE
            endif

		    if (constant50 <= constant50)
                goto INSN_18364E8D2
            endif

		    INSN_18364E8CE:

		    INSN_18364E8D2:

		    [instruction error - managed method being called is null]

		    if (float42 != 0)
                goto INSN_18364E8F2
            endif

		    if ( <= constant50)
                goto INSN_18364E8F6
            endif

		    INSN_18364E8F2:

		    INSN_18364E8F6:

		    [instruction error - managed method being called is null]

		    if (float42 != 0)
                goto INSN_18364E913
            endif

		    if (constant62 <= constant62)
                goto INSN_18364E920
            endif

		    INSN_18364E913:

		    INSN_18364E920:

		    .WriteRegister<Unity.Mathematics.float4>()

		    System.Int32 int325 = .ReadRegister<System.Int32>(int322) //(Int32 registerIndex)
		    Position2 = int325

		    System.Int32 int326 = .ReadRegister<System.Int32>(int323) //(Int32 registerIndex)
		    System.Int64 local59 = 1
		    int323 = int324
		    if (Position2 < int326) int326 = Position2

		    .WriteRegister<System.Int32>(int323, local59) //(Int32 registerIndex, T value)

		    Unity.Mathematics.int2 int2 = .ReadRegister<Unity.Mathematics.int2>(int322) //(Int32 registerIndex)

		    Unity.Mathematics.int2 int22 = .ReadRegister<Unity.Mathematics.int2>(int323) //(Int32 registerIndex)
		    if (int2 >= int22) System.Int32 local65 = int22.x
		    if (int2 >= int22) System.Int32 local66 = int22.x

		    Unity.Mathematics.int3 int3 = .ReadRegister<Unity.Mathematics.int3>()
		    System.Int64 local71 = 1
		    int322 = int323
		    System.Int32 int327 = int3.z

		    Unity.Mathematics.int3 int32 = .ReadRegister<Unity.Mathematics.int3>()
		    System.Int32 int328 = int32.z
		    if (int327 >= int328) int327 = int328

		    Unity.Mathematics.int4 int4 = .ReadRegister<Unity.Mathematics.int4>()
		    int322 = int323

		    Unity.Mathematics.int4 int42 = .ReadRegister<Unity.Mathematics.int4>()

		    System.Double double = .ReadRegister<System.Double>(int322) //(Int32 registerIndex)

		    System.Double double2 = .ReadRegister<System.Double>(int323) //(Int32 registerIndex)

		    System.Boolean isNaN = System.Double.IsNaN(double2) //(Double d)

		    if (isNaN != False)
                goto INSN_18364EC94
            endif

		    if (isNaN <= False)
                goto INSN_18364EC97
            endif

		    INSN_18364EC94:
		    double2 = double

		    INSN_18364EC97:
		    System.Int64 local90 = 1

		    .WriteRegister<System.Double>(int324, local90) //(Int32 registerIndex, T value)
		endif
        
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor()


