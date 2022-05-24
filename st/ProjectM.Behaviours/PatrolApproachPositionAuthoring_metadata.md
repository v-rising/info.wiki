Type: ProjectM.Behaviours.PatrolApproachPositionAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: SeekedDistance
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: PositionRegister
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CF5080
		Ram Offset 0x180cf5c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: seekedDistance
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: positionRegister
			Type: System.String
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x00CF4F50
		Ram Offset 0x180cf5b50
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x00CF5100
		Ram Offset 0x180cf5d00
		Virtual Method Slot: 5
