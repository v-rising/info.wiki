Type: ProjectM.Behaviours.TryFindServantRoamPathAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: OutPosition
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: OutPathRequestEntityRegister
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00B6B700
		Ram Offset 0x180b6c300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: outPosition
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: outPathRequestEntityRegister
			Type: System.String
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x00B6B5A0
		Ram Offset 0x180b6c1a0
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x00B6B780
		Ram Offset 0x180b6c380
		Virtual Method Slot: 5
