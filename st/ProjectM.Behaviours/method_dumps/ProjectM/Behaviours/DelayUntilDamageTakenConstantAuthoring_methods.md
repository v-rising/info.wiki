Type: DelayUntilDamageTakenConstantAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.DelayUntilDamageTakenConstantAuthoring
	System.Void .ctor(System.Single healthLossThreshold)

		base..ctor(null) //(BehaviourTreeNodeAuthoring[] children)
		this.HealthLossThreshold = healthLossThreshold
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.DelayUntilDamageTakenConstantAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.Single healthLossThreshold = this.HealthLossThreshold

		System.String string = base.NewGuid()

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(string, "HealthThresholdRegister", 1) //(String guid, String name, BlackboardRegisterType type)

		base.RegisterReferencedField<System.Single>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.DelayUntilDamageTakenConstant>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.DelayUntilDamageTakenConstantAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 83


