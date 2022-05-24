Type: Float_GreaterThanMonitorAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Float_GreaterThanMonitorAuthoring
	System.Void .ctor(System.Single value, System.String register, System.Boolean invert)

		base..ctor(null) //(BehaviourTreeNodeAuthoring[] children)
		this.Register = register
		this.Value = value
		this.Invert = invert
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Float_GreaterThanMonitorAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)

		if (constant1 == 0)
		endif
        
		System.Single value = this.Value
		ulong local3 = 0
		System.String register = this.Register
		System.Int32 1 = 1

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(register, 1) //(String guid, BlackboardRegisterType type)
		System.Boolean invert = this.Invert

		base.RegisterReferencedField<System.Single>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.Float_GreaterThanMonitor>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Float_GreaterThanMonitorAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 20


