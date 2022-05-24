Type: GetCastleWorkstationInteractPointDataAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.GetCastleWorkstationInteractPointDataAuthoring
	System.Void .ctor(System.String workstationEntityRegister, System.String positionRegister, System.String rotationRegister)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		this.WorkstationEntityRegister = workstationEntityRegister
		this.PositionRegister = positionRegister
		this.RotationRegister = rotationRegister



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.GetCastleWorkstationInteractPointDataAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String workstationEntityRegister = this.WorkstationEntityRegister
		System.Int32 10 = 10

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(workstationEntityRegister, 10) //(String guid, BlackboardRegisterType type)
		System.String positionRegister = this.PositionRegister
		System.Int32 3 = 3

		System.Int32 orAddRegister2 = blackboardBuilder.GetOrAddRegister(positionRegister, 3) //(String guid, BlackboardRegisterType type)
		System.String rotationRegister = this.RotationRegister
		System.Int32 9 = 9

		System.Int32 orAddRegister3 = blackboardBuilder.GetOrAddRegister(rotationRegister, 9) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Entities.Entity>()

		base.RegisterReferencedField<Unity.Mathematics.float3>()
		orAddRegister = orAddRegister3

		base.RegisterReferencedField<Unity.Mathematics.quaternion>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.GetCastleWorkstationInteractPointData>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.GetCastleWorkstationInteractPointDataAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 108


