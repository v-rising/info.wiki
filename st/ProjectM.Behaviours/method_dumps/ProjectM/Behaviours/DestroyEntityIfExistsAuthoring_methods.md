Type: DestroyEntityIfExistsAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.DestroyEntityIfExistsAuthoring
	System.Void .ctor(System.String register, System.Boolean failIfDoesntExist)

		base..ctor()
		this.Register = register
		this.FailIfDoesntExist = failIfDoesntExist
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.DestroyEntityIfExistsAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String register = this.Register
		System.Int32 10 = 10

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(register, 10) //(String guid, BlackboardRegisterType type)
		System.Boolean failIfDoesntExist = this.FailIfDoesntExist

		base.RegisterReferencedField<Unity.Entities.Entity>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.DestroyEntityIfExists>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.DestroyEntityIfExistsAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 85


