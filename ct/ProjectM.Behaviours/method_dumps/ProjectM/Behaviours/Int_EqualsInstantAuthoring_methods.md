Type: Int_EqualsInstantAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Int_EqualsInstantAuthoring
	System.Void .ctor(System.String register, System.Int32 value)

		if (constant1 == 0)
		endif
        

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		this.Register = register
		this.Value = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Int_EqualsInstantAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String register = this.Register
		System.Int32 5 = 5

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(register, 5) //(String guid, BlackboardRegisterType type)
		System.Int32 value = this.Value

		base.RegisterReferencedField<System.Int32>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.Int_EqualsInstant>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Int_EqualsInstantAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 41


