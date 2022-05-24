Type: ProjectM.Behaviours.Relocate_Stuck_FindPosAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: TargetEntityRegister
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
		File Offset 0x02467400
		Ram Offset 0x182468600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetEntityRegister
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: outRegister
			Type: System.String
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x02467310
		Ram Offset 0x182468510
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x02467480
		Ram Offset 0x182468680
		Virtual Method Slot: 5
