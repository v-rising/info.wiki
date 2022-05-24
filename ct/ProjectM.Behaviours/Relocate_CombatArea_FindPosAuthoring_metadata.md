Type: ProjectM.Behaviours.Relocate_CombatArea_FindPosAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: CombatAreaDistance
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: MinAngle
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: HomePosRegister
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: TargetEntityRegister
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
		File Offset 0x02466910
		Ram Offset 0x182467b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: combatAreaDistance
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: minAngle
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: homePosRegister
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: targetEntityRegister
			Type: System.String
			Default Value: 
		Parameter 4:
			Name: outRegister
			Type: System.String
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x024667D0
		Ram Offset 0x1824679d0
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x014D3880
		Ram Offset 0x1814d4a80
		Virtual Method Slot: 5
