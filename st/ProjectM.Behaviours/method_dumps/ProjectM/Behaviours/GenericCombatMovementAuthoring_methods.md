Type: GenericCombatMovementAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.GenericCombatMovementAuthoring
	System.Void .ctor(System.Single combatAreaRelocateDistance, System.Single collisionChangeDirectionCooldown, System.String entityRegister, System.String exitReasonRegister)

		base..ctor(null) //(BehaviourTreeNodeAuthoring[] children)
		this.EntityRegister = entityRegister
		this.CombatAreaRelocateDistance = combatAreaRelocateDistance
		this.CollisionChangeDirectionCooldown = collisionChangeDirectionCooldown
		this.ExitReasonRegister = 0



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.GenericCombatMovementAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.Single combatAreaRelocateDistance = this.CombatAreaRelocateDistance
		System.Single collisionChangeDirectionCooldown = this.CollisionChangeDirectionCooldown
		System.String entityRegister = this.EntityRegister
		System.Int32 10 = 10

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(entityRegister, 10) //(String guid, BlackboardRegisterType type)
		System.String exitReasonRegister = this.ExitReasonRegister
		System.Int32 5 = 5

		System.Int32 orAddRegister2 = blackboardBuilder.GetOrAddRegister(exitReasonRegister, 5) //(String guid, BlackboardRegisterType type)

		System.String string = base.NewGuid()

		System.Int32 orAddRegister3 = blackboardBuilder.GetOrAddRegister(string, "LastBlockTimeRegister", 13) //(String guid, String name, BlackboardRegisterType type)

		System.String string2 = base.NewGuid()

		System.Int32 orAddRegister4 = blackboardBuilder.GetOrAddRegister(string2, "LastStuckCheckTime", 13) //(String guid, String name, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Entities.Entity>()

		base.RegisterReferencedField<System.Int32>()
		orAddRegister = orAddRegister3

		base.RegisterReferencedField<System.Double>()

		base.RegisterReferencedField<System.Double>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.GenericCombatMovement>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.GenericCombatMovementAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 107


