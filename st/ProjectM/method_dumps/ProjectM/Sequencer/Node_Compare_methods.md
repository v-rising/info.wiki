Type: Node_Compare


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Compare
	System.Void .ctor(System.String input1, System.String input2, System.String output, ProjectM.Sequencer.CompareType compareType)

		base..ctor()
		this._InputName1 = input1
		this._InputName2 = input2
		this._OutputName = output
		this._CompareType = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Compare
	System.Boolean IsNodeValid(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String _OutputName = this._OutputName

		System.Boolean boolean = blackboardBuilder.HasRegister(_OutputName) //(String guid)

		if (boolean != False)
		    System.String _InputName1 = this._InputName1

		    System.Boolean boolean2 = blackboardBuilder.HasRegister(_InputName1) //(String guid)

		    if (boolean2 != False)
		        System.String _InputName2 = this._InputName2

		        System.Boolean boolean3 = blackboardBuilder.HasRegister(_InputName2) //(String guid)
		        return boolean3
		    endif
            
		    ulong local11 = 0
		    return local11
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Compare
	System.Void Convert(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder, Stunlock.Sequencer.GraphWriter& graphWriter)
		System.Int32 Position = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position) //(T value)
		System.Int32 Position2 = graphWriter.<Position>k__BackingField
		 += Position2
		graphWriter.<Position>k__BackingField = Write
		System.String _InputName1 = this._InputName1

		Stunlock.Sequencer.BlackboardRegisterType registerType = blackboardBuilder.GetRegisterType(_InputName1) //(String guid)
		System.Int32 local10 = registerType.value__
		System.Int32 Position3 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position3) //(T value)
		System.Int32 Position4 = graphWriter.<Position>k__BackingField
		 += Position4
		graphWriter.<Position>k__BackingField = Write
		System.String _InputName12 = this._InputName1

		System.Int32 registerIndex = blackboardBuilder.GetRegisterIndex(_InputName12) //(String guid)
		local10 = registerIndex
		System.Int32 Position5 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position5) //(T value)
		System.Int32 Position6 = graphWriter.<Position>k__BackingField
		 += Position6
		graphWriter.<Position>k__BackingField = Write
		System.String _InputName2 = this._InputName2

		System.Int32 registerIndex2 = blackboardBuilder.GetRegisterIndex(_InputName2) //(String guid)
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
		graphWriter.<Position>k__BackingField = Position9

		.Write<System.Int32>(Position9) //(T value)
		System.Int32 Position10 = graphWriter.<Position>k__BackingField
		 += Position10
		graphWriter.<Position>k__BackingField = Write
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_Compare
	static System.Void Function(Stunlock.Sequencer.GraphReader& graphReader, Stunlock.Sequencer.Blackboard& blackboard)
		System.Int32 Position = graphReader.<Position>k__BackingField

		System.Int32 int32 = .Read<System.Int32>()
		graphReader.<Position>k__BackingField = Position

		System.Int32 int322 = .Read<System.Int32>()
		graphReader.<Position>k__BackingField = Position

		System.Int32 int323 = .Read<System.Int32>()
		graphReader.<Position>k__BackingField = Position

		System.Int32 int324 = .Read<System.Int32>()
		System.Int32 Position2 = graphReader.<Position>k__BackingField
		graphReader.<Position>k__BackingField = Position

		System.Int32 int325 = .Read<System.Int32>()
		 += Position2

		if (int32 == 1)

		    System.Single single = .ReadRegister<System.Single>(int322) //(Int32 registerIndex)

		    System.Single single2 = .ReadRegister<System.Single>(int323) //(Int32 registerIndex)

		    if (int325 <= 5)
		         += constant27

		        if (int325 == 5)

		            if (int325 == 5)
		            endif
                    
		            System.Int64 local21 = 1

		            .WriteRegister<System.Boolean>(int324, local21) //(Int32 registerIndex, T value)
		        endif
                
		        return
		    endif
            

		    if (int32 != 5)
                goto INSN_184D133CC
            endif

		    System.Int32 int326 = .ReadRegister<System.Int32>(int322) //(Int32 registerIndex)
		    Position2 = int326

		    System.Int32 int327 = .ReadRegister<System.Int32>(int323) //(Int32 registerIndex)

		    if (int325 > int32)
                goto INSN_184D132EA
            endif
		     += constant37
		    System.Int64 local25 = 1
		    System.Boolean local26 = Position2 == int327

		    .WriteRegister<System.Boolean>(int324, local25) //(Int32 registerIndex, T value)
		    System.Boolean local28 = Position2 > local25
		    System.Boolean local29 = Position2 <= local25
		    System.Boolean local30 = Position2 < local25
		    System.Boolean local31 = Position2 <= local25

		    INSN_184D133CC:

		    if (int32 != 11)
                goto INSN_184D132EA
            endif

		    System.Boolean boolean = .ReadRegister<System.Boolean>(int322) //(Int32 registerIndex)

		    System.Boolean boolean2 = .ReadRegister<System.Boolean>(int323) //(Int32 registerIndex)

		    if (int325 > 5)
                goto INSN_184D132EA
            endif
		     += constant46
		    System.Int64 local34 = 1
		    System.Boolean local35 = boolean == boolean2

		    .WriteRegister<System.Boolean>(int324, local34) //(Int32 registerIndex, T value)
		    System.Boolean local37 = boolean != local34
		    System.Int64 local38 = 1

		    .WriteRegister<System.Boolean>(int324, local38) //(Int32 registerIndex, T value)

		    if (boolean == False)
                goto INSN_184D1349B
            endif
		    System.Boolean local41 = local38 == 0

		    INSN_184D1349B:
		    local37 = local41
		    System.Int64 local42 = 1

		    .WriteRegister<System.Boolean>(int324, local42) //(Int32 registerIndex, T value)

		    if (boolean == False)
                goto INSN_184D134CF
            endif

		    INSN_184D134CF:
		    System.Boolean local46 = local42 == 0
		    local37 = local46
		    System.Int64 local47 = 1

		    .WriteRegister<System.Boolean>(int324, local47) //(Int32 registerIndex, T value)

		    if (boolean == False)
                goto INSN_184D13516
            endif
		    ulong local49 = 0

		    if (boolean == False)
                goto INSN_184D1351A
            endif

		    INSN_184D13516:

		    INSN_184D1351A:
		     += 155
		     += 167
		     += 176
		     += 181
		     += 190
		     += 103
		     += 148
		     += 156
		     += 168
		     += 180
		     += 192
		     += 54
		     += 99
		     += 143
		     += 196
		     += 0


