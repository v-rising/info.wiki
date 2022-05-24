Type: DelayUntilDamageTakenAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.DelayUntilDamageTakenAuthoring
	System.Void .ctor(System.String healthLossThresholdRegister)

		base..ctor()
		this.HealthLossThresholdRegister = healthLossThresholdRegister



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.DelayUntilDamageTakenAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)

		if (constant1 == 0)
		endif
        
		System.String healthLossThresholdRegister = this.HealthLossThresholdRegister
		System.Int32 1 = 1

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(healthLossThresholdRegister, 1) //(String guid, BlackboardRegisterType type)

		System.String string = base.NewGuid()

		System.Int32 orAddRegister2 = blackboardBuilder.GetOrAddRegister(string, "HealthThresholdRegister", 1) //(String guid, String name, BlackboardRegisterType type)

		base.RegisterReferencedField<System.Single>()

		base.RegisterReferencedField<System.Single>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.DelayUntilDamageTaken>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.DelayUntilDamageTakenAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 84


