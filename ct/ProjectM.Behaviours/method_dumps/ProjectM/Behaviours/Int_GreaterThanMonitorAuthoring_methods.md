Type: Int_GreaterThanMonitorAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Int_GreaterThanMonitorAuthoring
	System.Void .ctor(System.Int32 value, System.String register, System.Boolean invert)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		this.Register = register
		this.Value = value
		this.Invert = invert
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Int_GreaterThanMonitorAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		ulong local2 = 0
		System.Int32 value = this.Value
		System.String register = this.Register
		System.Int32 5 = 5

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(register, 5) //(String guid, BlackboardRegisterType type)
		System.Boolean invert = this.Invert

		base.RegisterReferencedField<System.Int32>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.Int_GreaterThanMonitor>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Int_GreaterThanMonitorAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 44


