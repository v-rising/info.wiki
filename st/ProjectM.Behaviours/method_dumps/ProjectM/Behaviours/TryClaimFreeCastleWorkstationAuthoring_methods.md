Type: TryClaimFreeCastleWorkstationAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TryClaimFreeCastleWorkstationAuthoring
	System.Void .ctor(System.String outRegister)

		base..ctor()
		this.OutRegister = outRegister



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TryClaimFreeCastleWorkstationAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)

		if (constant1 == 0)
		endif
        
		System.String outRegister = this.OutRegister
		System.Int32 10 = 10

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(outRegister, 10) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Entities.Entity>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.TryClaimFreeCastleWorkstation>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TryClaimFreeCastleWorkstationAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 153


