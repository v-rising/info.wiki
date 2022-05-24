Type: Relocate_CombatArea_FindPosAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Relocate_CombatArea_FindPosAuthoring
	System.Void .ctor(System.Single combatAreaDistance, System.Single minAngle, System.String homePosRegister, System.String targetEntityRegister, System.String outRegister)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		this.HomePosRegister = homePosRegister
		this.CombatAreaDistance = combatAreaDistance
		this.MinAngle = minAngle
		this.TargetEntityRegister = 0
		this.OutRegister = 0



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Relocate_CombatArea_FindPosAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.Single combatAreaDistance = this.CombatAreaDistance
		System.Single minAngle = this.MinAngle
		System.String homePosRegister = this.HomePosRegister
		System.Int32 3 = 3

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(homePosRegister, 3) //(String guid, BlackboardRegisterType type)
		System.String targetEntityRegister = this.TargetEntityRegister
		System.Int32 10 = 10

		System.Int32 orAddRegister2 = blackboardBuilder.GetOrAddRegister(targetEntityRegister, 10) //(String guid, BlackboardRegisterType type)
		System.String outRegister = this.OutRegister
		System.Int32 3 = 3

		System.Int32 orAddRegister3 = blackboardBuilder.GetOrAddRegister(outRegister, 3) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Mathematics.float3>()

		base.RegisterReferencedField<Unity.Entities.Entity>()
		orAddRegister = orAddRegister3

		base.RegisterReferencedField<Unity.Mathematics.float3>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.Relocate_CombatArea_FindPos>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Relocate_CombatArea_FindPosAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 140


