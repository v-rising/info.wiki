Type: ProjectM.Behaviours.TryFindFirstWalkableAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: StartRegister
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: EndRegister
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: MapCollisionRadiusRegister
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Field: OutRegister
		Type: System.String
		Offset in Defining Type: 0x38
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00B6B2D0
		Ram Offset 0x180b6bed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: startRegister
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: endRegister
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: mapCollisionRadiusRegister
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: outRegister
			Type: System.String
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x00B6B170
		Ram Offset 0x180b6bd70
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x00B6B380
		Ram Offset 0x180b6bf80
		Virtual Method Slot: 5
