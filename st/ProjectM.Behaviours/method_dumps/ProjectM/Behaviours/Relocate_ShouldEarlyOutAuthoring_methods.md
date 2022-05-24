Type: Relocate_ShouldEarlyOutAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Relocate_ShouldEarlyOutAuthoring
	System.Void .ctor(System.Single maxAngle, System.Single minTime, System.String targetEntityRegister)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		this.TargetEntityRegister = targetEntityRegister
		this.MaxAngle = maxAngle
		this.MinTime = minTime



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Relocate_ShouldEarlyOutAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.Single maxAngle = this.MaxAngle
		System.Single minTime = this.MinTime
		System.String targetEntityRegister = this.TargetEntityRegister
		System.Int32 10 = 10

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(targetEntityRegister, 10) //(String guid, BlackboardRegisterType type)

		System.String string = base.NewGuid()

		System.Int32 orAddRegister2 = blackboardBuilder.GetOrAddRegister(string, "StartTimeRegister", 13) //(String guid, String name, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Entities.Entity>()

		base.RegisterReferencedField<System.Double>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.Relocate_ShouldEarlyOut>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Relocate_ShouldEarlyOutAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 141


