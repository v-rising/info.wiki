Type: Node_EvaluateCurve


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_EvaluateCurve
	System.Void .ctor(System.String input, System.String output, System.Int32 curveGuid)

		base..ctor()
		this._InputName = input
		this._Output = output
		this._CurveGuid = curveGuid
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_EvaluateCurve
	System.Boolean IsNodeValid(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String _InputName = this._InputName

		System.Boolean boolean = blackboardBuilder.HasRegister(_InputName) //(String guid)

		if (boolean == False)
		    return boolean
		endif
        
		System.String _Output = this._Output

		System.Boolean boolean2 = blackboardBuilder.HasRegister(_Output) //(String guid)
		return boolean2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_EvaluateCurve
	System.Void Convert(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder, Stunlock.Sequencer.GraphWriter& graphWriter)
		System.Int32 Position = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position) //(T value)
		System.Int32 Position2 = graphWriter.<Position>k__BackingField
		 += Position2
		graphWriter.<Position>k__BackingField = Write
		System.String _InputName = this._InputName

		System.Int32 registerIndex = blackboardBuilder.GetRegisterIndex(_InputName) //(String guid)
		System.Int32 Position3 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position3) //(T value)
		System.Int32 Position4 = graphWriter.<Position>k__BackingField
		 += Position4
		graphWriter.<Position>k__BackingField = Write
		System.String _Output = this._Output

		System.Int32 registerIndex2 = blackboardBuilder.GetRegisterIndex(_Output) //(String guid)
		registerIndex = registerIndex2
		System.Int32 Position5 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position5) //(T value)
		graphWriter.<Position>k__BackingField = Position5

		.Write<System.Int32>(Position5) //(T value)
		System.Int32 Position6 = graphWriter.<Position>k__BackingField
		 += Position6
		graphWriter.<Position>k__BackingField = Write
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_EvaluateCurve
	static System.Void Function(Stunlock.Sequencer.GraphReader& graphReader, Stunlock.Sequencer.Blackboard& blackboard, ProjectM.CurveCollection curveCollection)
		System.Int32 Position = graphReader.<Position>k__BackingField

		System.Int32 int32 = .Read<System.Int32>()
		graphReader.<Position>k__BackingField = Position

		System.Int32 int322 = .Read<System.Int32>()
		graphReader.<Position>k__BackingField = Position

		System.Int32 int323 = .Read<System.Int32>()
		System.Int32 Position2 = graphReader.<Position>k__BackingField
		int323 += Position2
		graphReader.<Position>k__BackingField = int323

		System.Single single = .ReadRegister<System.Single>(int32) //(Int32 registerIndex)
		int32 = int323

		System.Boolean boolean = curveCollection.TryGetValue()

		if (boolean != False)

		    System.Single single2 = .Evaluate(single) //(Single t)
		    System.Int64 local20 = 1
		    int32 = int322

		    .WriteRegister<System.Single>(int32, local20) //(Int32 registerIndex, T value)
		endif
        
		return


