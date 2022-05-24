Type: ProjectM.Behaviours.AttackEntityCastOptionAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: ForceAimInMoveDirection
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: AbilityIndexRegister
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: EntityRegister
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Field: CooldownRegister
		Type: System.String
		Offset in Defining Type: 0x38
		Has Default: False

	Field: InterruptCastOnTargetDeath
		Type: System.String
		Offset in Defining Type: 0x40
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026913B0
		Ram Offset 0x1826925b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: forceAimInMoveDirection
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: abilityIndexRegister
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: entityRegister
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: cooldownRegister
			Type: System.String
			Default Value: 
		Parameter 4:
			Name: interruptCastOnTargetDeath
			Type: System.String
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x02691040
		Ram Offset 0x182692240
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x02691460
		Ram Offset 0x182692660
		Virtual Method Slot: 5
