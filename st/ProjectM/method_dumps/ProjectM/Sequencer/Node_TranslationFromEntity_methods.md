Type: Node_TranslationFromEntity


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_TranslationFromEntity
	System.Void .ctor(System.String input, System.String output1, System.String output2)

		base..ctor()
		this._InputName = input
		this._Output1Name = output1
		this._Output2Name = output2



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_TranslationFromEntity
	System.Boolean IsNodeValid(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String _InputName = this._InputName

		System.Boolean boolean = blackboardBuilder.HasRegister(_InputName) //(String guid)

		if (boolean == False)
		    return boolean
		endif
        
		System.String _Output1Name = this._Output1Name

		System.Boolean boolean2 = blackboardBuilder.HasRegister(_Output1Name) //(String guid)

		if (boolean2 == False)
            goto INSN_184D11CA3
        endif
		return True

		INSN_184D11CA3:
		System.String _Output2Name = this._Output2Name

		System.Boolean boolean3 = .HasRegister(_Output2Name) //(String guid)
		return boolean3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_TranslationFromEntity
	System.Void Convert(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder, Stunlock.Sequencer.GraphWriter& graphWriter)
		System.String _Output1Name = this._Output1Name

		System.Boolean boolean = blackboardBuilder.HasRegister(_Output1Name) //(String guid)
		System.String _Output2Name = this._Output2Name

		System.Boolean boolean2 = blackboardBuilder.HasRegister(_Output2Name) //(String guid)
		System.Int32 Position = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position) //(T value)
		System.Int32 Position2 = graphWriter.<Position>k__BackingField
		boolean2 += Position2
		graphWriter.<Position>k__BackingField = boolean2
		System.String _InputName = this._InputName

		System.Int32 registerIndex = blackboardBuilder.GetRegisterIndex(_InputName) //(String guid)
		System.Int32 Position3 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position3) //(T value)
		graphWriter.<Position>k__BackingField = Position3

		.Write<System.Boolean>(Position3) //(T value)
		graphWriter.<Position>k__BackingField = Position3

		if (boolean != False)
		    System.String _Output1Name2 = this._Output1Name

		    System.Int32 registerIndex2 = blackboardBuilder.GetRegisterIndex(_Output1Name2) //(String guid)
		    System.Int32 Position4 = graphWriter.<Position>k__BackingField

		    .Write<System.Int32>(Position4) //(T value)
		    graphWriter.<Position>k__BackingField = Position4
		endif
        
		boolean = boolean2

		.Write<System.Boolean>(Position3) //(T value)
		System.Int32 Position5 = graphWriter.<Position>k__BackingField
		 += Position5
		graphWriter.<Position>k__BackingField = Write

		if (boolean2 == False)
            goto INSN_184D2048A
        endif
		System.String _Output2Name2 = this._Output2Name

		System.Int32 registerIndex3 = blackboardBuilder.GetRegisterIndex(_Output2Name2) //(String guid)
		System.Int32 Position6 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position6) //(T value)
		System.Int32 Position7 = graphWriter.<Position>k__BackingField
		 += Position7
		graphWriter.<Position>k__BackingField = Write

		INSN_184D2048A:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_TranslationFromEntity
	static System.Void Function(Stunlock.Sequencer.GraphReader& graphReader, Stunlock.Sequencer.Blackboard& blackboard, Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.LocalToWorld> getLocalToWorld)

		System.Int32 int32 = .Read<System.Int32>()
		System.Int32 Position = graphReader.<Position>k__BackingField
		int32 += Position
		graphReader.<Position>k__BackingField = int32

		if (int32 != 0)

		    graphReader..ctor(int32) //(T value)
		else
		    ulong local8 = 0
		endif
        

		if (local8 == 0)
            goto INSN_184D2061B
        endif

		graphReader..ctor(local8) //(T value)

		INSN_184D2061B:

		Unity.Entities.Entity entity = .ReadRegister<Unity.Entities.Entity>(int32) //(Int32 registerIndex)

		System.Boolean boolean = getLocalToWorld.HasComponent(entity) //(Entity entity)

		if (boolean == False)
            goto INSN_184D20740
        endif

		Unity.Transforms.LocalToWorld item = getLocalToWorld.Item
		  = item.
		  = item.
		  = item.

		System.Int32 value = getLocalToWorld.Value

		System.Int32 value2 = getLocalToWorld.Value
		  = value2.

		.WriteRegister<Unity.Mathematics.float3>()

		System.Int32 value3 = .Value
		value = value3

		System.Int32 value4 = .Value

		.WriteRegister<Unity.Mathematics.quaternion>()

		INSN_184D20740:
		return


