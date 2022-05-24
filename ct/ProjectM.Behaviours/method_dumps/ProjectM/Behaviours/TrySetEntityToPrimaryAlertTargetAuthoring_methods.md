Type: TrySetEntityToPrimaryAlertTargetAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TrySetEntityToPrimaryAlertTargetAuthoring
	System.Void .ctor(System.String register)

		base..ctor()
		this.Register = register



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TrySetEntityToPrimaryAlertTargetAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)

		if (constant1 == 0)
		endif
        
		System.String register = this.Register
		System.Int32 10 = 10

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(register, 10) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Entities.Entity>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.TrySetEntityToPrimaryAlertTarget>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TrySetEntityToPrimaryAlertTargetAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 161


