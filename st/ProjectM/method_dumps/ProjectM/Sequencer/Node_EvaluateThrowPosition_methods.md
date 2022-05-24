Type: Node_EvaluateThrowPosition


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_EvaluateThrowPosition
	System.Void .ctor(System.String inputT, System.String inputStartPos, System.String inputEndPos, System.String inputHeight, System.String output)

		base..ctor()
		this._InputTName = inputT
		this._InputStartPosName = inputStartPos
		this._InputEndPosName = inputEndPos
		this._InputHeightName = 0
		this._Output = 0



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_EvaluateThrowPosition
	System.Boolean IsNodeValid(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String _InputTName = this._InputTName

		System.Boolean boolean = blackboardBuilder.HasRegister(_InputTName) //(String guid)

		if (boolean != False)
		    System.String _InputStartPosName = this._InputStartPosName

		    System.Boolean boolean2 = blackboardBuilder.HasRegister(_InputStartPosName) //(String guid)

		    if (boolean2 != False)
		        System.String _InputEndPosName = this._InputEndPosName

		        System.Boolean boolean3 = blackboardBuilder.HasRegister(_InputEndPosName) //(String guid)

		        if (boolean3 != False)
		            System.String _InputHeightName = this._InputHeightName

		            System.Boolean boolean4 = blackboardBuilder.HasRegister(_InputHeightName) //(String guid)

		            if (boolean4 != False)
		                System.String _Output = this._Output

		                System.Boolean boolean5 = blackboardBuilder.HasRegister(_Output) //(String guid)
		                return boolean5
		            endif
                    
		            ulong local17 = 0
		            return local17
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_EvaluateThrowPosition
	System.Void Convert(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder, Stunlock.Sequencer.GraphWriter& graphWriter)
		System.Int32 Position = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position) //(T value)
		System.Int32 Position2 = graphWriter.<Position>k__BackingField
		 += Position2
		graphWriter.<Position>k__BackingField = Write
		System.String _InputTName = this._InputTName

		System.Int32 registerIndex = blackboardBuilder.GetRegisterIndex(_InputTName) //(String guid)
		System.Int32 Position3 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position3) //(T value)
		System.Int32 Position4 = graphWriter.<Position>k__BackingField
		 += Position4
		graphWriter.<Position>k__BackingField = Write
		System.String _InputStartPosName = this._InputStartPosName

		System.Int32 registerIndex2 = blackboardBuilder.GetRegisterIndex(_InputStartPosName) //(String guid)
		registerIndex = registerIndex2
		System.Int32 Position5 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position5) //(T value)
		System.Int32 Position6 = graphWriter.<Position>k__BackingField
		 += Position6
		graphWriter.<Position>k__BackingField = Write
		System.String _InputEndPosName = this._InputEndPosName

		System.Int32 registerIndex3 = blackboardBuilder.GetRegisterIndex(_InputEndPosName) //(String guid)
		registerIndex = registerIndex3
		System.Int32 Position7 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position7) //(T value)
		System.Int32 Position8 = graphWriter.<Position>k__BackingField
		 += Position8
		graphWriter.<Position>k__BackingField = Write
		System.String _InputHeightName = this._InputHeightName

		System.Int32 registerIndex4 = blackboardBuilder.GetRegisterIndex(_InputHeightName) //(String guid)
		registerIndex = registerIndex4
		System.Int32 Position9 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position9) //(T value)
		System.Int32 Position10 = graphWriter.<Position>k__BackingField
		 += Position10
		graphWriter.<Position>k__BackingField = Write
		System.String _Output = this._Output

		System.Int32 registerIndex5 = blackboardBuilder.GetRegisterIndex(_Output) //(String guid)
		registerIndex = registerIndex5
		System.Int32 Position11 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position11) //(T value)
		System.Int32 Position12 = graphWriter.<Position>k__BackingField
		 += Position12
		graphWriter.<Position>k__BackingField = Write
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_EvaluateThrowPosition
	static System.Void Function(Stunlock.Sequencer.GraphReader& graphReader, Stunlock.Sequencer.Blackboard& blackboard)
		System.Int32 Position = graphReader.<Position>k__BackingField

		System.Int32 int32 = .Read<System.Int32>()
		graphReader.<Position>k__BackingField = Position

		System.Int32 int322 = .Read<System.Int32>()
		graphReader.<Position>k__BackingField = Position

		System.Int32 int323 = .Read<System.Int32>()
		graphReader.<Position>k__BackingField = Position

		System.Int32 int324 = .Read<System.Int32>()
		graphReader.<Position>k__BackingField = Position

		System.Int32 int325 = .Read<System.Int32>()
		System.Int32 Position2 = graphReader.<Position>k__BackingField
		int325 += Position2
		graphReader.<Position>k__BackingField = int325

		System.Single single = .ReadRegister<System.Single>(int32) //(Int32 registerIndex)

		[instruction error - managed method being called is null]

		if (int325 == 0)

		    if (single > 1)
		    endif
            
		endif
        

		[instruction error - managed method being called is null]
		ulong local22 = 0

		if (int325 != 0)
            goto INSN_184D1513D
        endif

		if (local22 <= single)
            goto INSN_184D15140
        endif

		INSN_184D1513D:
		ulong local23 = 0

		INSN_184D15140:

		Unity.Mathematics.float3 float3 = .ReadRegister<Unity.Mathematics.float3>()
		int322 = int323
		System.Single single2 = float3.z

		Unity.Mathematics.float3 float32 = .ReadRegister<Unity.Mathematics.float3>()
		System.Single single3 = float32.z
		System.Single local33 = local22 * 0.5

		System.Single single4 = .ReadRegister<System.Single>(int324) //(Int32 registerIndex)
		System.Single local35 = local23 * 3.1415927
		int324 = int325

		.WriteRegister<Unity.Mathematics.float3>()
		return


