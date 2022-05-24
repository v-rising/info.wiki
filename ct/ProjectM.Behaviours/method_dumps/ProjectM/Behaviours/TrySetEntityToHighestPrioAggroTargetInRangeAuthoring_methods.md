Type: TrySetEntityToHighestPrioAggroTargetInRangeAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TrySetEntityToHighestPrioAggroTargetInRangeAuthoring
	System.Void .ctor(System.Single range, System.String register)

		base..ctor(null) //(BehaviourTreeNodeAuthoring[] children)
		this.Register = register
		this.Range = range



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TrySetEntityToHighestPrioAggroTargetInRangeAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.Single range = this.Range
		System.String register = this.Register
		System.Int32 10 = 10

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(register, 10) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Entities.Entity>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.TrySetEntityToHighestPrioAggroTargetInRange>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TrySetEntityToHighestPrioAggroTargetInRangeAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 159


