Type: TrySetEntityToClosestWithRelationAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TrySetEntityToClosestWithRelationAuthoring
	System.Void .ctor(ProjectM.UnitRelation relation, System.Boolean requireLineOfSight, System.String outRegister, System.Single maxDistance, System.Boolean includeSelf)
		System.Int32 local6 = relation.value__

		base..ctor()
		this.OutRegister = outRegister
		this.Relation = local6
		this.RequireLineOfSight = requireLineOfSight
		this.MaxDistance = 0
		this.IncludeSelf = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TrySetEntityToClosestWithRelationAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		ulong local2 = 0
		ProjectM.UnitRelation relation = this.Relation
		System.Boolean requireLineOfSight = this.RequireLineOfSight
		System.String outRegister = this.OutRegister
		System.Int32 10 = 10

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(outRegister, 10) //(String guid, BlackboardRegisterType type)
		System.Boolean includeSelf = this.IncludeSelf
		System.Single maxDistance = this.MaxDistance

		base.RegisterReferencedField<Unity.Entities.Entity>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.TrySetEntityToClosestWithRelation>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TrySetEntityToClosestWithRelationAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 157


