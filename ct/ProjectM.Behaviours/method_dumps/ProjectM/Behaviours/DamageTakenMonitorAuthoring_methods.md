Type: DamageTakenMonitorAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.DamageTakenMonitorAuthoring
	System.Void .ctor(System.String amountRegister, System.String sourceRegister, System.Boolean invert)

		base..ctor()
		this.AmountRegister = amountRegister
		this.SourceRegister = sourceRegister
		this.Invert = invert
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.DamageTakenMonitorAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String amountRegister = this.AmountRegister
		ulong local3 = 0

		if (amountRegister == 0)
		else
		    System.Int32 1 = 1

		    System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(amountRegister, 1) //(String guid, BlackboardRegisterType type)
		endif
        

		..ctor(True, orAddRegister) //(Boolean hasValue, Int32 blackboardIndex)
		System.String sourceRegister = this.SourceRegister

		if (sourceRegister != 0)
            goto INSN_18283808B
        endif

		INSN_18283808B:
		System.Int32 10 = 10

		System.Int32 orAddRegister2 = blackboardBuilder.GetOrAddRegister(sourceRegister, 10) //(String guid, BlackboardRegisterType type)

		..ctor(True, orAddRegister2) //(Boolean hasValue, Int32 blackboardIndex)
		System.Boolean invert = this.Invert

		base.RegisterReferencedField<System.Single>(local3) //(OptionalSharedField`1 field)

		base.RegisterReferencedField<Unity.Entities.Entity>(local3) //(OptionalSharedField`1 field)

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.DamageTakenMonitor>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.DamageTakenMonitorAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 14


