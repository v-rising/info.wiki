Type: AttackEntityCastOptionAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.AttackEntityCastOptionAuthoring
	System.Void .ctor(System.Boolean forceAimInMoveDirection, System.String abilityIndexRegister, System.String entityRegister, System.String cooldownRegister, System.String interruptCastOnTargetDeath)

		base..ctor()
		this.AbilityIndexRegister = abilityIndexRegister
		this.ForceAimInMoveDirection = forceAimInMoveDirection
		this.EntityRegister = entityRegister
		this.CooldownRegister = 0
		this.InterruptCastOnTargetDeath = 0



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.AttackEntityCastOptionAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		ulong local3 = 0
		System.String abilityIndexRegister = this.AbilityIndexRegister
		System.Int32 5 = 5

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(abilityIndexRegister, 5) //(String guid, BlackboardRegisterType type)
		System.String entityRegister = this.EntityRegister
		System.Int32 10 = 10

		System.Int32 orAddRegister2 = blackboardBuilder.GetOrAddRegister(entityRegister, 10) //(String guid, BlackboardRegisterType type)
		System.String cooldownRegister = this.CooldownRegister
		System.Int32 1 = 1

		System.Int32 orAddRegister3 = blackboardBuilder.GetOrAddRegister(cooldownRegister, 1) //(String guid, BlackboardRegisterType type)
		System.String interruptCastOnTargetDeath = this.InterruptCastOnTargetDeath

		if (interruptCastOnTargetDeath == 0)
		else
		    System.Int32 11 = 11

		    System.Int32 orAddRegister4 = blackboardBuilder.GetOrAddRegister(interruptCastOnTargetDeath, 11) //(String guid, BlackboardRegisterType type)
		endif
        

		blackboardBuilder..ctor(True, orAddRegister4) //(Boolean hasValue, Int32 blackboardIndex)
		ulong local17 = 0

		System.Guid guid = System.Guid.NewGuid()

		System.String string = .ToString()

		System.Int32 orAddRegister5 = blackboardBuilder.GetOrAddRegister(string, "InitialCastsCompletedRegister", 5) //(String guid, String name, BlackboardRegisterType type)
		ulong local23 = 0

		System.Guid guid2 = System.Guid.NewGuid()

		System.String string2 = .ToString()

		System.Int32 orAddRegister6 = blackboardBuilder.GetOrAddRegister(string2, "LastTargetPos", 2) //(String guid, String name, BlackboardRegisterType type)

		base.RegisterReferencedField<System.Int32>()

		base.RegisterReferencedField<Unity.Entities.Entity>()

		base.RegisterReferencedField<System.Single>()

		base.RegisterReferencedField<System.Boolean>()
		orAddRegister2 = orAddRegister5

		base.RegisterReferencedField<System.Int32>()

		base.RegisterReferencedField<Unity.Mathematics.float2>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.AttackEntityCastOption>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.AttackEntityCastOptionAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 75


