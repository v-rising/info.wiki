Type: RemoveEntityFromAggroListsAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.RemoveEntityFromAggroListsAuthoring
	System.Void .ctor(System.String entityRegister)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		this.EntityRegister = entityRegister



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.RemoveEntityFromAggroListsAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String entityRegister = this.EntityRegister
		System.Int32 10 = 10

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(entityRegister, 10) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Entities.Entity>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.RemoveEntityFromAggroLists>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.RemoveEntityFromAggroListsAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 143


