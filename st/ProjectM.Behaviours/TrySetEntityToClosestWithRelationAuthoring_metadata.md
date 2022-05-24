Type: ProjectM.Behaviours.TrySetEntityToClosestWithRelationAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: Relation
		Type: ProjectM.UnitRelation
		Offset in Defining Type: 0x20
		Has Default: False

	Field: RequireLineOfSight
		Type: System.Boolean
		Offset in Defining Type: 0x24
		Has Default: False

	Field: OutRegister
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: MaxDistance
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: IncludeSelf
		Type: System.Boolean
		Offset in Defining Type: 0x34
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00B6C390
		Ram Offset 0x180b6cf90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: relation
			Type: ProjectM.UnitRelation
			Default Value: 
		Parameter 1:
			Name: requireLineOfSight
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: outRegister
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: maxDistance
			Type: System.Single
			Default Value: 3.402823E+38
		Parameter 4:
			Name: includeSelf
			Type: System.Boolean
			Default Value: False
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x00B6C2A0
		Ram Offset 0x180b6cea0
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x00B6C430
		Ram Offset 0x180b6d030
		Virtual Method Slot: 5
