Type: EvaluateCastOptionsAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsAuthoring
	System.Void .ctor(ProjectM.PrefabGUID castOptionsPrefab, System.String outTargetEntityRegister, System.String outAbilityIndexRegister, System.String outInterruptOnTargetDeathRegister, System.String outCooldownRegister)
		System.Int32 local6 = castOptionsPrefab.GuidHash

		base..ctor()
		this.OutTargetEntityRegister = outTargetEntityRegister
		this.CastOptionsPrefab = local6
		this.OutAbilityIndexRegister = outAbilityIndexRegister
		this.OutInterruptOnTargetDeathRegister = 0
		this.OutCooldownRegister = 0



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		ProjectM.PrefabGUID castOptionsPrefab = this.CastOptionsPrefab

		System.String string = base.NewGuid()

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(string, "RequestEntityRegister", 10) //(String guid, String name, BlackboardRegisterType type)
		System.String outTargetEntityRegister = this.OutTargetEntityRegister
		System.Int32 10 = 10

		System.Int32 orAddRegister2 = blackboardBuilder.GetOrAddRegister(outTargetEntityRegister, 10) //(String guid, BlackboardRegisterType type)
		System.String outAbilityIndexRegister = this.OutAbilityIndexRegister
		System.Int32 5 = 5

		System.Int32 orAddRegister3 = blackboardBuilder.GetOrAddRegister(outAbilityIndexRegister, 5) //(String guid, BlackboardRegisterType type)
		System.String outInterruptOnTargetDeathRegister = this.OutInterruptOnTargetDeathRegister
		System.Int32 11 = 11

		System.Int32 orAddRegister4 = blackboardBuilder.GetOrAddRegister(outInterruptOnTargetDeathRegister, 11) //(String guid, BlackboardRegisterType type)
		System.String outCooldownRegister = this.OutCooldownRegister
		System.Int32 1 = 1

		System.Int32 orAddRegister5 = blackboardBuilder.GetOrAddRegister(outCooldownRegister, 1) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Entities.Entity>()

		base.RegisterReferencedField<Unity.Entities.Entity>()

		base.RegisterReferencedField<System.Int32>()
		orAddRegister2 = orAddRegister4

		base.RegisterReferencedField<System.Boolean>()

		base.RegisterReferencedField<System.Single>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.EvaluateCastOptions>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptionsAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 90


