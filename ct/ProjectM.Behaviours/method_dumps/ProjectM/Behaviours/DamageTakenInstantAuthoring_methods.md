Type: DamageTakenInstantAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.DamageTakenInstantAuthoring
	System.Void .ctor(System.String amountRegister, System.String sourceRegister)

		base..ctor()
		this.AmountRegister = amountRegister
		this.SourceRegister = sourceRegister



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.DamageTakenInstantAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String amountRegister = this.AmountRegister

		if (amountRegister == 0)
		else
		    System.Int32 1 = 1

		    System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(amountRegister, 1) //(String guid, BlackboardRegisterType type)
		endif
        

		..ctor(True, orAddRegister) //(Boolean hasValue, Int32 blackboardIndex)
		System.String sourceRegister = this.SourceRegister

		if (sourceRegister != 0)
            goto INSN_182837E3E
        endif

		INSN_182837E3E:
		System.Int32 10 = 10

		System.Int32 orAddRegister2 = blackboardBuilder.GetOrAddRegister(sourceRegister, 10) //(String guid, BlackboardRegisterType type)

		..ctor(True, orAddRegister2) //(Boolean hasValue, Int32 blackboardIndex)

		base.RegisterReferencedField<System.Single>()

		base.RegisterReferencedField<Unity.Entities.Entity>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.DamageTakenInstant>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.DamageTakenInstantAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 13


