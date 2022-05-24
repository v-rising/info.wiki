Type: ProjectM.Behaviours.Relocate_ShouldEarlyOutAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: MaxAngle
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: MinTime
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: TargetEntityRegister
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02466EA0
		Ram Offset 0x1824680a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: maxAngle
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: minTime
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: targetEntityRegister
			Type: System.String
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x02466D60
		Ram Offset 0x182467f60
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x02466F30
		Ram Offset 0x182468130
		Virtual Method Slot: 5
