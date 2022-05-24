Type: ProjectM.Behaviours.EntityVelocityToBlackboardAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: EntityRegister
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
		File Offset 0x02839F80
		Ram Offset 0x18283b180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityRegister
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: outRegister
			Type: System.String
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x02839E90
		Ram Offset 0x18283b090
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x0283A000
		Ram Offset 0x18283b200
		Virtual Method Slot: 5
