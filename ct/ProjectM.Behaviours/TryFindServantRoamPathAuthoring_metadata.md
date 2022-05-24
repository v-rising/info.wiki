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
		File Offset 0x022801E0
		Ram Offset 0x1822813e0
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
		File Offset 0x02280080
		Ram Offset 0x182281280
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x02280260
		Ram Offset 0x182281460
		Virtual Method Slot: 5
