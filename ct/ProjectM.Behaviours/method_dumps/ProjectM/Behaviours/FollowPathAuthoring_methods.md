Type: FollowPathAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.FollowPathAuthoring
	System.Void .ctor(System.String pathRequestEntityRegister)

		if (constant1 == 0)
		endif
        

		base..ctor()
		this.PathRequestEntityRegister = pathRequestEntityRegister



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.FollowPathAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String pathRequestEntityRegister = this.PathRequestEntityRegister

		if (pathRequestEntityRegister == 0)
		else
		    System.Int32 10 = 10

		    System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(pathRequestEntityRegister, 10) //(String guid, BlackboardRegisterType type)
		endif
        

		..ctor(True, orAddRegister) //(Boolean hasValue, Int32 blackboardIndex)

		base.RegisterReferencedField<Unity.Entities.Entity>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.FollowPath>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.FollowPathAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 106


