Type: Node_Split


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Split
	System.Void .ctor(System.String output1, System.String output2, System.String output3, System.String output4, System.String input)

		base..ctor()
		this._InputGuid = 0
		this._Output1Guid = output1
		this._Output2Guid = output2
		this._Output3Guid = output3
		this._Output4Guid = 0



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Split
	System.Boolean IsNodeValid(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String _InputGuid = this._InputGuid

		System.Boolean boolean = blackboardBuilder.HasRegister(_InputGuid) //(String guid)

		if (boolean == False)
		    return boolean
		endif
        
		System.String _Output1Guid = this._Output1Guid

		System.Boolean boolean2 = blackboardBuilder.HasRegister(_Output1Guid) //(String guid)

		if (boolean2 != False)
            goto INSN_183652C35
        endif
		System.String _Output2Guid = this._Output2Guid

		System.Boolean boolean3 = blackboardBuilder.HasRegister(_Output2Guid) //(String guid)

		if (boolean3 != False)
            goto INSN_183652C35
        endif
		System.String _Output3Guid = this._Output3Guid

		System.Boolean boolean4 = blackboardBuilder.HasRegister(_Output3Guid) //(String guid)

		if (boolean4 != False)
            goto INSN_183652C35
        endif
		System.String _Output4Guid = this._Output4Guid

		System.Boolean boolean5 = blackboardBuilder.HasRegister(_Output4Guid) //(String guid)
		return boolean5

		INSN_183652C35:
		return True
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Split
	System.Void Convert(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder, Stunlock.Sequencer.GraphWriter& graphWriter)
		System.String _Output1Guid = this._Output1Guid

		System.Boolean boolean = blackboardBuilder.HasRegister(_Output1Guid) //(String guid)
		System.String _Output2Guid = this._Output2Guid

		System.Boolean boolean2 = blackboardBuilder.HasRegister(_Output2Guid) //(String guid)
		System.String _Output3Guid = this._Output3Guid

		System.Boolean boolean3 = blackboardBuilder.HasRegister(_Output3Guid) //(String guid)
		System.String _Output4Guid = this._Output4Guid

		System.Boolean boolean4 = blackboardBuilder.HasRegister(_Output4Guid) //(String guid)
		System.Int32 Position = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position) //(T value)
		System.Int32 Position2 = graphWriter.<Position>k__BackingField
		boolean4 += Position2
		graphWriter.<Position>k__BackingField = boolean4
		System.String _InputGuid = this._InputGuid

		Stunlock.Sequencer.BlackboardRegisterType registerType = blackboardBuilder.GetRegisterType(_InputGuid) //(String guid)
		System.Int32 local22 = registerType.value__
		System.Int32 Position3 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position3) //(T value)
		System.Int32 Position4 = graphWriter.<Position>k__BackingField
		 += Position4
		graphWriter.<Position>k__BackingField = Write
		System.String _InputGuid2 = this._InputGuid

		System.Int32 registerIndex = blackboardBuilder.GetRegisterIndex(_InputGuid2) //(String guid)
		local22 = registerIndex
		System.Int32 Position5 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position5) //(T value)
		graphWriter.<Position>k__BackingField = Position5

		.Write<System.Boolean>(Position5) //(T value)
		graphWriter.<Position>k__BackingField = Position5

		if (boolean != False)
		    System.String _Output1Guid2 = this._Output1Guid

		    System.Int32 registerIndex2 = blackboardBuilder.GetRegisterIndex(_Output1Guid2) //(String guid)
		    System.Int32 Position6 = graphWriter.<Position>k__BackingField

		    .Write<System.Int32>(Position6) //(T value)
		    graphWriter.<Position>k__BackingField = Position6
		endif
        
		boolean = boolean2

		.Write<System.Boolean>(Position5) //(T value)
		graphWriter.<Position>k__BackingField = Position5

		if (boolean2 == False)
            goto INSN_1836522CE
        endif
		System.String _Output2Guid2 = this._Output2Guid

		System.Int32 registerIndex3 = blackboardBuilder.GetRegisterIndex(_Output2Guid2) //(String guid)
		System.Int32 Position7 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position7) //(T value)
		graphWriter.<Position>k__BackingField = Position7

		INSN_1836522CE:

		.Write<System.Boolean>(Position7) //(T value)
		graphWriter.<Position>k__BackingField = Position7

		if (boolean3 == False)
            goto INSN_183652365
        endif
		System.String _Output3Guid2 = this._Output3Guid

		System.Int32 registerIndex4 = blackboardBuilder.GetRegisterIndex(_Output3Guid2) //(String guid)
		System.Int32 Position8 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position8) //(T value)
		graphWriter.<Position>k__BackingField = Position8

		INSN_183652365:

		.Write<System.Boolean>(Position8) //(T value)
		System.Int32 Position9 = graphWriter.<Position>k__BackingField
		 += Position9
		graphWriter.<Position>k__BackingField = Write

		if (boolean4 == False)
            goto INSN_1836523F5
        endif
		System.String _Output4Guid2 = this._Output4Guid

		System.Int32 registerIndex5 = blackboardBuilder.GetRegisterIndex(_Output4Guid2) //(String guid)
		System.Int32 Position10 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position10) //(T value)
		System.Int32 Position11 = graphWriter.<Position>k__BackingField
		 += Position11
		graphWriter.<Position>k__BackingField = Write

		INSN_1836523F5:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Split
	static System.Void Function(Stunlock.Sequencer.GraphReader& graphReader, Stunlock.Sequencer.Blackboard& blackboard)
		System.Int32 Position = graphReader.<Position>k__BackingField

		System.Int32 int32 = .Read<System.Int32>()
		graphReader.<Position>k__BackingField = Position

		System.Int32 int322 = .Read<System.Int32>()
		System.Int32 Position2 = graphReader.<Position>k__BackingField
		int322 += Position2
		graphReader.<Position>k__BackingField = int322

		if (int322 != 0)

		    graphReader..ctor(int322) //(T value)
		else
		    ulong local10 = 0
		endif
        

		if (local10 == 0)
            goto INSN_1836525E4
        endif

		graphReader..ctor(local10) //(T value)

		INSN_1836525E4:

		if (local10 == 0)
            goto INSN_183652629
        endif

		graphReader..ctor(local10) //(T value)

		INSN_183652629:

		if (local10 == 0)
            goto INSN_18365266C
        endif

		graphReader..ctor(local10) //(T value)

		INSN_18365266C:

		if (local10 > 7)
            goto INSN_183652B73
        endif
		graphReader += constant38

		Unity.Mathematics.float2 float2 = .ReadRegister<Unity.Mathematics.float2>(int322) //(Int32 registerIndex)

		if ( == 0)
            goto INSN_1836526F1
        endif

		System.Int32 value = .Value
		System.Int64 local14 = 1

		.WriteRegister<System.Single>(value, local14) //(Int32 registerIndex, T value)

		INSN_1836526F1:

		if ( == 0)
            goto INSN_183652B73
        endif

		System.Int32 value2 = .Value

		Unity.Mathematics.float3 float3 = .ReadRegister<Unity.Mathematics.float3>()

		if ( == 0)
            goto INSN_183652785
        endif

		System.Int32 value3 = .Value
		System.Int64 local22 = 1

		.WriteRegister<System.Single>(value3, local22) //(Int32 registerIndex, T value)

		INSN_183652785:

		if ( == 0)
            goto INSN_1836527C1
        endif

		System.Int32 value4 = .Value
		System.Int64 local25 = 1

		.WriteRegister<System.Single>(value4, local25) //(Int32 registerIndex, T value)

		INSN_1836527C1:

		if ( == 0)
            goto INSN_183652B73
        endif

		System.Int32 value5 = .Value

		Unity.Mathematics.int2 int2 = .ReadRegister<Unity.Mathematics.int2>(int322) //(Int32 registerIndex)

		if ( == 0)
            goto INSN_18365284D
        endif

		System.Int32 value6 = .Value
		System.Int32 local31 = int2.x
		System.Int64 local32 = 1

		.WriteRegister<System.Int32>(value6, local32) //(Int32 registerIndex, T value)

		INSN_18365284D:

		if ( == 0)
            goto INSN_183652B73
        endif

		System.Int32 value7 = .Value
		System.Int32 local35 = int2.x
		System.Int64 local36 = 1

		.WriteRegister<System.Int32>(value7, local36) //(Int32 registerIndex, T value)

		Unity.Mathematics.int3 int3 = .ReadRegister<Unity.Mathematics.int3>()

		if ( == 0)
            goto INSN_183652900
        endif

		System.Int32 value8 = .Value
		System.Int64 local43 = 1

		.WriteRegister<System.Int32>(value8, local43) //(Int32 registerIndex, T value)

		INSN_183652900:

		if ( == 0)
            goto INSN_18365293F
        endif

		System.Int32 value9 = .Value
		System.Int64 local46 = 1

		.WriteRegister<System.Int32>(value9, local46) //(Int32 registerIndex, T value)

		INSN_18365293F:

		if ( == 0)
            goto INSN_183652B73
        endif

		System.Int32 value10 = .Value

		Unity.Mathematics.int4 int4 = .ReadRegister<Unity.Mathematics.int4>()

		if ( == 0)
            goto INSN_1836529C8
        endif

		System.Int32 value11 = .Value
		System.Int64 local53 = 1

		.WriteRegister<System.Int32>(value11, local53) //(Int32 registerIndex, T value)

		INSN_1836529C8:

		if ( == 0)
            goto INSN_183652A06
        endif

		System.Int32 value12 = .Value
		System.Int64 local56 = 1

		.WriteRegister<System.Int32>(value12, local56) //(Int32 registerIndex, T value)

		INSN_183652A06:

		if ( == 0)
            goto INSN_183652A44
        endif

		System.Int32 value13 = .Value
		System.Int64 local59 = 1

		.WriteRegister<System.Int32>(value13, local59) //(Int32 registerIndex, T value)

		INSN_183652A44:

		if ( == 0)
            goto INSN_183652B73
        endif

		Unity.Mathematics.quaternion quaternion = .ReadRegister<Unity.Mathematics.quaternion>()

		if ( == 0)
            goto INSN_183652ABF
        endif

		System.Int32 value14 = .Value
		System.Int64 local65 = 1

		.WriteRegister<System.Single>(value14, local65) //(Int32 registerIndex, T value)

		INSN_183652ABF:

		if ( == 0)
            goto INSN_183652AFB
        endif

		System.Int32 value15 = .Value
		System.Int64 local68 = 1

		.WriteRegister<System.Single>(value15, local68) //(Int32 registerIndex, T value)

		INSN_183652AFB:

		if ( == 0)
            goto INSN_183652B37
        endif

		System.Int32 value16 = .Value
		System.Int64 local71 = 1

		.WriteRegister<System.Single>(value16, local71) //(Int32 registerIndex, T value)

		INSN_183652B37:

		if ( == 0)
            goto INSN_183652B73
        endif

		System.Int32 value17 = .Value
		System.Int64 local74 = 1

		.WriteRegister<System.Single>(value17, local74) //(Int32 registerIndex, T value)

		INSN_183652B73:
		return
		blackboard += constant116
		 += constant117


