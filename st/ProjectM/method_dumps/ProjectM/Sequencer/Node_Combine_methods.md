Type: Node_Combine


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Combine
	System.Void .ctor(System.String output1, System.String output2, System.String output3, System.String input1, System.String input2, System.String input3, System.String input4)

		base..ctor()
		this._Output1Guid = output1
		this._Output2Guid = output2
		this._Output3Guid = output3
		this._Input1Guid = 0
		this._Input2Guid = 0
		this._Input3Guid = 0
		this._Input4Guid = 0



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Combine
	System.Boolean IsNodeValid(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String _Input1Guid = this._Input1Guid

		System.Boolean boolean = blackboardBuilder.HasRegister(_Input1Guid) //(String guid)

		if (boolean != False)
		    System.String _Input2Guid = this._Input2Guid

		    System.Boolean boolean2 = blackboardBuilder.HasRegister(_Input2Guid) //(String guid)

		    if (boolean2 != False)
		        System.String _Input3Guid = this._Input3Guid

		        System.Boolean boolean3 = blackboardBuilder.HasRegister(_Input3Guid) //(String guid)

		        if (boolean3 != False)
		            System.String _Output1Guid = this._Output1Guid

		            System.Boolean boolean4 = blackboardBuilder.HasRegister(_Output1Guid) //(String guid)

		            if (boolean4 == False)
		                System.String _Output2Guid = this._Output2Guid

		                System.Boolean boolean5 = blackboardBuilder.HasRegister(_Output2Guid) //(String guid)

		                if (boolean5 == False)
		                    System.String _Output3Guid = this._Output3Guid

		                    System.Boolean boolean6 = blackboardBuilder.HasRegister(_Output3Guid) //(String guid)
		                    return boolean6
		                endif
                        
		                return True
		            endif
                    
		            ulong local20 = 0
		            return local20
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Combine
	System.Void Convert(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder, Stunlock.Sequencer.GraphWriter& graphWriter)

		if (constant1 == 0)
		endif
        
		System.String _Output1Guid = this._Output1Guid

		System.Boolean boolean = blackboardBuilder.HasRegister(_Output1Guid) //(String guid)
		System.String _Output2Guid = this._Output2Guid

		System.Boolean boolean2 = blackboardBuilder.HasRegister(_Output2Guid) //(String guid)
		System.String _Output3Guid = this._Output3Guid

		System.Boolean boolean3 = blackboardBuilder.HasRegister(_Output3Guid) //(String guid)
		System.Int32 Position = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position) //(T value)
		System.Int32 Position2 = graphWriter.<Position>k__BackingField
		boolean3 += Position2
		graphWriter.<Position>k__BackingField = boolean3
		System.String _Input1Guid = this._Input1Guid

		Stunlock.Sequencer.BlackboardRegisterType registerType = blackboardBuilder.GetRegisterType(_Input1Guid) //(String guid)
		System.Int32 local19 = registerType.value__
		System.Int32 Position3 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position3) //(T value)
		System.Int32 Position4 = graphWriter.<Position>k__BackingField
		 += Position4
		graphWriter.<Position>k__BackingField = Write
		System.String _Input1Guid2 = this._Input1Guid

		System.Int32 registerIndex = blackboardBuilder.GetRegisterIndex(_Input1Guid2) //(String guid)
		local19 = registerIndex
		System.Int32 Position5 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position5) //(T value)
		System.Int32 Position6 = graphWriter.<Position>k__BackingField
		 += Position6
		graphWriter.<Position>k__BackingField = Write
		System.String _Input2Guid = this._Input2Guid

		System.Int32 registerIndex2 = blackboardBuilder.GetRegisterIndex(_Input2Guid) //(String guid)
		local19 = registerIndex2
		System.Int32 Position7 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position7) //(T value)
		System.Int32 Position8 = graphWriter.<Position>k__BackingField
		 += Position8
		graphWriter.<Position>k__BackingField = Write
		System.String _Input3Guid = this._Input3Guid

		System.Int32 registerIndex3 = blackboardBuilder.GetRegisterIndex(_Input3Guid) //(String guid)
		local19 = registerIndex3
		System.Int32 Position9 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position9) //(T value)
		System.Int32 Position10 = graphWriter.<Position>k__BackingField
		 += Position10
		graphWriter.<Position>k__BackingField = Write
		System.String _Input4Guid = this._Input4Guid

		System.Int32 registerIndex4 = blackboardBuilder.GetRegisterIndex(_Input4Guid) //(String guid)
		local19 = registerIndex4
		System.Int32 Position11 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position11) //(T value)
		graphWriter.<Position>k__BackingField = Position11

		.Write<System.Boolean>(Position11) //(T value)
		graphWriter.<Position>k__BackingField = Position11

		if (boolean == False)
            goto INSN_184D12462
        endif
		System.String _Output1Guid2 = this._Output1Guid

		System.Int32 registerIndex5 = blackboardBuilder.GetRegisterIndex(_Output1Guid2) //(String guid)
		System.Int32 Position12 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position12) //(T value)
		graphWriter.<Position>k__BackingField = Position12

		INSN_184D12462:

		.Write<System.Boolean>(Position12) //(T value)
		graphWriter.<Position>k__BackingField = Position12

		if (boolean2 == False)
            goto INSN_184D124F4
        endif
		System.String _Output2Guid2 = this._Output2Guid

		System.Int32 registerIndex6 = blackboardBuilder.GetRegisterIndex(_Output2Guid2) //(String guid)
		System.Int32 Position13 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position13) //(T value)
		graphWriter.<Position>k__BackingField = Position13

		INSN_184D124F4:

		.Write<System.Boolean>(Position13) //(T value)
		System.Int32 Position14 = graphWriter.<Position>k__BackingField
		 += Position14
		graphWriter.<Position>k__BackingField = Write

		if (boolean3 == False)
            goto INSN_184D12584
        endif
		System.String _Output3Guid2 = this._Output3Guid

		System.Int32 registerIndex7 = blackboardBuilder.GetRegisterIndex(_Output3Guid2) //(String guid)
		System.Int32 Position15 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position15) //(T value)
		System.Int32 Position16 = graphWriter.<Position>k__BackingField
		 += Position16
		graphWriter.<Position>k__BackingField = Write

		INSN_184D12584:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Combine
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

		if (int325 != 0)

		    graphReader..ctor(int325) //(T value)
		else
		    ulong local19 = 0
		endif
        

		if (local19 == 0)
            goto INSN_184D12808
        endif

		graphReader..ctor(local19) //(T value)

		INSN_184D12808:

		if (local19 == 0)
            goto INSN_184D1284B
        endif

		graphReader..ctor(local19) //(T value)

		INSN_184D1284B:

		if (int32 == 1)
            goto INSN_184D12A79
        endif

		if (int32 != 5)
            goto INSN_184D12CEA
        endif

		System.Int32 value = graphReader.Value

		System.Int32 int326 = .ReadRegister<System.Int32>(int322) //(Int32 registerIndex)

		System.Int32 int327 = .ReadRegister<System.Int32>(int323) //(Int32 registerIndex)
		int323 = value

		.WriteRegister<Unity.Mathematics.int2>()

		System.Int32 value2 = .Value

		System.Int32 int328 = .ReadRegister<System.Int32>(int322) //(Int32 registerIndex)
		value = int328

		System.Int32 int329 = .ReadRegister<System.Int32>(int323) //(Int32 registerIndex)

		System.Int32 int3210 = .ReadRegister<System.Int32>(int32) //(Int32 registerIndex)
		int32 = value2

		.WriteRegister<Unity.Mathematics.int3>()

		System.Int32 value3 = .Value

		System.Int32 int3211 = .ReadRegister<System.Int32>(int322) //(Int32 registerIndex)
		value2 = int3211

		System.Int32 int3212 = .ReadRegister<System.Int32>(int323) //(Int32 registerIndex)
		value = int3212

		System.Int32 int3213 = .ReadRegister<System.Int32>(int32) //(Int32 registerIndex)

		System.Int32 int3214 = .ReadRegister<System.Int32>()

		.WriteRegister<Unity.Mathematics.int4>()

		INSN_184D12A79:

		System.Int32 value4 = .Value
		value = value4

		System.Single single = .ReadRegister<System.Single>(int322) //(Int32 registerIndex)

		System.Single single2 = .ReadRegister<System.Single>(int323) //(Int32 registerIndex)
		int323 = value

		.WriteRegister<Unity.Mathematics.float2>()

		System.Int32 value5 = .Value
		value = value5

		System.Single single3 = .ReadRegister<System.Single>(int322) //(Int32 registerIndex)

		System.Single single4 = .ReadRegister<System.Single>(int323) //(Int32 registerIndex)
		single = single4

		System.Single single5 = .ReadRegister<System.Single>(int32) //(Int32 registerIndex)
		single = single3
		int32 = value

		.WriteRegister<Unity.Mathematics.float3>()

		System.Int32 value6 = .Value
		value = value6

		System.Single single6 = .ReadRegister<System.Single>(int322) //(Int32 registerIndex)

		System.Single single7 = .ReadRegister<System.Single>(int323) //(Int32 registerIndex)
		single3 = single7

		System.Single single8 = .ReadRegister<System.Single>(int32) //(Int32 registerIndex)
		single = single8

		System.Single single9 = .ReadRegister<System.Single>()
		single6 = single3
		single6 = single
		single6 = single9

		.WriteRegister<Unity.Mathematics.float4>()

		INSN_184D12CEA:
		return


