Type: IsWithinRangeInstantAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.IsWithinRangeInstantAuthoring
	System.Void .ctor(System.Single range, System.String register)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		this.Register = register
		this.Range = range



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.IsWithinRangeInstantAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)

		if (constant1 == 0)
		endif
        
		System.Single range = this.Range
		System.String register = this.Register
		System.Int32 3 = 3

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(register, 3) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Mathematics.float3>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.IsWithinRangeInstant>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.IsWithinRangeInstantAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 61


