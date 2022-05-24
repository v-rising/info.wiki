Type: Node_Lerp


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Lerp
	System.Void .ctor(System.String inputX, System.String inputY, System.String inputS, System.String output)

		base..ctor()
		this._InputXName = inputX
		this._InputYName = inputY
		this._InputSName = inputS
		this._Output = 0



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Lerp
	System.Boolean IsNodeValid(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String _InputXName = this._InputXName

		System.Boolean boolean = blackboardBuilder.HasRegister(_InputXName) //(String guid)

		if (boolean != False)
		    System.String _InputSName = this._InputSName

		    System.Boolean boolean2 = blackboardBuilder.HasRegister(_InputSName) //(String guid)

		    if (boolean2 != False)
		        System.String _InputYName = this._InputYName

		        System.Boolean boolean3 = blackboardBuilder.HasRegister(_InputYName) //(String guid)

		        if (boolean3 != False)
		            System.String _Output = this._Output

		            System.Boolean boolean4 = blackboardBuilder.HasRegister(_Output) //(String guid)
		            return boolean4
		        endif
                
		        ulong local14 = 0
		        return local14
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Lerp
	System.Void Convert(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder, Stunlock.Sequencer.GraphWriter& graphWriter)
		System.Int32 Position = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position) //(T value)
		System.Int32 Position2 = graphWriter.<Position>k__BackingField
		 += Position2
		graphWriter.<Position>k__BackingField = Write
		System.String _InputXName = this._InputXName

		Stunlock.Sequencer.BlackboardRegisterType registerType = blackboardBuilder.GetRegisterType(_InputXName) //(String guid)
		System.Int32 local10 = registerType.value__

		.Write<Stunlock.Sequencer.BlackboardRegisterType>()
		System.Int32 Position3 = graphWriter.<Position>k__BackingField
		 += Position3
		graphWriter.<Position>k__BackingField = Write
		System.String _InputXName2 = this._InputXName

		System.Int32 registerIndex = blackboardBuilder.GetRegisterIndex(_InputXName2) //(String guid)
		local10 = registerIndex
		System.Int32 Position4 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position4) //(T value)
		System.Int32 Position5 = graphWriter.<Position>k__BackingField
		 += Position5
		graphWriter.<Position>k__BackingField = Write
		System.String _InputYName = this._InputYName

		System.Int32 registerIndex2 = blackboardBuilder.GetRegisterIndex(_InputYName) //(String guid)
		local10 = registerIndex2
		System.Int32 Position6 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position6) //(T value)
		System.Int32 Position7 = graphWriter.<Position>k__BackingField
		 += Position7
		graphWriter.<Position>k__BackingField = Write
		System.String _InputSName = this._InputSName

		System.Int32 registerIndex3 = blackboardBuilder.GetRegisterIndex(_InputSName) //(String guid)
		local10 = registerIndex3
		System.Int32 Position8 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position8) //(T value)
		System.Int32 Position9 = graphWriter.<Position>k__BackingField
		 += Position9
		graphWriter.<Position>k__BackingField = Write
		System.String _Output = this._Output

		System.Int32 registerIndex4 = blackboardBuilder.GetRegisterIndex(_Output) //(String guid)
		local10 = registerIndex4
		System.Int32 Position10 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position10) //(T value)
		System.Int32 Position11 = graphWriter.<Position>k__BackingField
		 += Position11
		graphWriter.<Position>k__BackingField = Write
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Lerp
	static System.Void Function(Stunlock.Sequencer.GraphReader& graphReader, Stunlock.Sequencer.Blackboard& blackboard)
		System.Int32 Position = graphReader.<Position>k__BackingField

		System.Int32 int32 = .Read<System.Int32>()
		graphReader.<Position>k__BackingField = Position

		System.Int32 int322 = .Read<System.Int32>()
		graphReader.<Position>k__BackingField = Position

		System.Int32 int323 = .Read<System.Int32>()
		System.Int32 Position2 = graphReader.<Position>k__BackingField
		graphReader.<Position>k__BackingField = Position

		System.Int32 int324 = .Read<System.Int32>()
		//UNKNOWN CLASS OFFSET READ HERE
		Position2. = Position

		System.Int32 int325 = .Read<System.Int32>()
		  = Position2.
		int325 += Position2
		Position. = int325

		System.Single single = .ReadRegister<System.Single>(int324) //(Int32 registerIndex)

		if (int32 == 1)

		    Unity.Mathematics.float4 float4 = .ReadRegister<Unity.Mathematics.float4>()
		    int322 = int323

		    Unity.Mathematics.float4 float42 = .ReadRegister<Unity.Mathematics.float4>()
		    int322 = int32

		    .WriteRegister<Unity.Mathematics.float4>()

		    Unity.Mathematics.float3 float3 = .ReadRegister<Unity.Mathematics.float3>()
		    int322 = int323

		    Unity.Mathematics.float3 float32 = .ReadRegister<Unity.Mathematics.float3>()

		    .WriteRegister<Unity.Mathematics.float3>()

		    Unity.Mathematics.float2 float2 = .ReadRegister<Unity.Mathematics.float2>(int322) //(Int32 registerIndex)
		    int322 = int323

		    Unity.Mathematics.float2 float22 = .ReadRegister<Unity.Mathematics.float2>(int322) //(Int32 registerIndex)

		    .WriteRegister<Unity.Mathematics.float2>()

		    System.Single single2 = .ReadRegister<System.Single>(int322) //(Int32 registerIndex)

		    System.Single single3 = .ReadRegister<System.Single>(int323) //(Int32 registerIndex)
		    System.Int64 local43 = 1

		    .WriteRegister<System.Single>(int323, local43) //(Int32 registerIndex, T value)
		endif
        
		return


