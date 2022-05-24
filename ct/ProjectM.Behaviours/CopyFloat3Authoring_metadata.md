Type: ProjectM.Behaviours.CopyFloat3Authoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: InRegister
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: OutRegister
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028368D0
		Ram Offset 0x182837ad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inRegister
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: outRegister
			Type: System.String
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x02836800
		Ram Offset 0x182837a00
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x014D35A0
		Ram Offset 0x1814d47a0
		Virtual Method Slot: 5
