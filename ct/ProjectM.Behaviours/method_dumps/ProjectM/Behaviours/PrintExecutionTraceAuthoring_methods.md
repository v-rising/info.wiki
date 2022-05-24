Type: PrintExecutionTraceAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PrintExecutionTraceAuthoring
	System.Void .ctor(Unity.Collections.FixedString64 id, System.Boolean printInitialize, System.Boolean printTick, System.Boolean printAbort)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		  = id.
		this.PrintInitialize = printInitialize
		this.Id = constant5
		this.PrintTick = printTick
		System.Byte byte0014 = id.bytes.offset0016.byte0014
		this. = 
		this.PrintAbort = 0
		System.Byte byte00142 = id.bytes.offset0032.byte0014
		this.Id.bytes.offset0016.byte0014 = byte0014
		this.Id.bytes.offset0032.byte0014 = byte00142
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PrintExecutionTraceAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		Unity.Collections.FixedString64 fixedString64 = this.Id
		  = this.
		System.Byte byte0014 = this.Id.bytes.offset0016.byte0014
		System.Byte byte00142 = this.Id.bytes.offset0032.byte0014

		System.String string = base.NewGuid()

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(string, "TicksRegister", 5) //(String guid, String name, BlackboardRegisterType type)
		System.Boolean printInitialize = this.PrintInitialize
		System.Boolean printTick = this.PrintTick
		System.Boolean printAbort = this.PrintAbort

		base.RegisterReferencedField<System.Int32>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.PrintExecutionTrace>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PrintExecutionTraceAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 134


