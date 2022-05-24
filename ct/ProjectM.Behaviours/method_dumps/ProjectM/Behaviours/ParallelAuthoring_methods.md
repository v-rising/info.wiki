Type: ParallelAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ParallelAuthoring
	System.Void .ctor(ProjectM.Behaviours.ParallelPolicy successPolicy, ProjectM.Behaviours.ParallelPolicy failPolicy, ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] children)
		System.Int32 local4 = failPolicy.value__
		System.Int32 local5 = successPolicy.value__

		base..ctor(children) //(BehaviourTreeNodeAuthoring[] children)
		this.SuccessPolicy = local5
		this.FailPolicy = local4
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ParallelAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		ProjectM.Behaviours.ParallelPolicy successPolicy = this.SuccessPolicy
		ProjectM.Behaviours.ParallelPolicy failPolicy = this.FailPolicy

		System.String string = base.NewGuid()

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(string, "SuccessCount", 5) //(String guid, String name, BlackboardRegisterType type)

		System.String string2 = base.NewGuid()

		System.Int32 orAddRegister2 = blackboardBuilder.GetOrAddRegister(string2, "FailCount", 5) //(String guid, String name, BlackboardRegisterType type)

		System.String string3 = base.NewGuid()

		System.Int32 orAddRegister3 = blackboardBuilder.GetOrAddRegister(string3, "Terminated", 11) //(String guid, String name, BlackboardRegisterType type)

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.Parallel>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ParallelAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 9


