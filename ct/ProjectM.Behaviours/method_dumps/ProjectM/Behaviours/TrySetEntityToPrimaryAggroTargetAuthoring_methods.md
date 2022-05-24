Type: TrySetEntityToPrimaryAggroTargetAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TrySetEntityToPrimaryAggroTargetAuthoring
	System.Void .ctor(System.String register)

		base..ctor()
		this.Register = register



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TrySetEntityToPrimaryAggroTargetAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String register = this.Register
		System.Int32 10 = 10

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(register, 10) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Entities.Entity>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.TrySetEntityToPrimaryAggroTarget>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TrySetEntityToPrimaryAggroTargetAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 160


