Type: DelayAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.DelayAuthoring
	System.Void .ctor(System.Single minTime, System.Single maxTime)

		base..ctor(null) //(BehaviourTreeNodeAuthoring[] children)
		this.MinTime = minTime
		this.MaxTime = maxTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.DelayAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.Single minTime = this.MinTime
		System.Single maxTime = this.MaxTime

		System.String string = base.NewGuid()

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(string, "ElapsedRegister", 1) //(String guid, String name, BlackboardRegisterType type)

		System.String string2 = base.NewGuid()

		System.Int32 orAddRegister2 = blackboardBuilder.GetOrAddRegister(string2, "DurationRegister", 1) //(String guid, String name, BlackboardRegisterType type)

		base.RegisterReferencedField<System.Single>()

		base.RegisterReferencedField<System.Single>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.Delay>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.DelayAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 82


