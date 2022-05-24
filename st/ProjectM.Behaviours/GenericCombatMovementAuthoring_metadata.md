Type: ProjectM.Behaviours.GenericCombatMovementAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: CombatAreaRelocateDistance
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: CollisionChangeDirectionCooldown
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: EntityRegister
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ExitReasonRegister
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01047D80
		Ram Offset 0x181048980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: combatAreaRelocateDistance
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: collisionChangeDirectionCooldown
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: entityRegister
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: exitReasonRegister
			Type: System.String
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x01047B90
		Ram Offset 0x181048790
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x01047E20
		Ram Offset 0x181048a20
		Virtual Method Slot: 5
