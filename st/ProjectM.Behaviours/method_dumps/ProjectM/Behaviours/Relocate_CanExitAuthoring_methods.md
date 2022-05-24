Type: Relocate_CanExitAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Relocate_CanExitAuthoring
	System.Void .ctor(System.String targetEntityRegister)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		this.TargetEntityRegister = targetEntityRegister



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Relocate_CanExitAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String targetEntityRegister = this.TargetEntityRegister
		System.Int32 10 = 10

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(targetEntityRegister, 10) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Entities.Entity>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.Relocate_CanExit>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Relocate_CanExitAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 139


