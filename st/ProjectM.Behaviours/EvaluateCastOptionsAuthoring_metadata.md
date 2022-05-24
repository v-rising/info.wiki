Type: ProjectM.Behaviours.EvaluateCastOptionsAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: CastOptionsPrefab
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x20
		Has Default: False

	Field: OutTargetEntityRegister
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: OutAbilityIndexRegister
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Field: OutInterruptOnTargetDeathRegister
		Type: System.String
		Offset in Defining Type: 0x38
		Has Default: False

	Field: OutCooldownRegister
		Type: System.String
		Offset in Defining Type: 0x40
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0103D0F0
		Ram Offset 0x18103dcf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: castOptionsPrefab
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: outTargetEntityRegister
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: outAbilityIndexRegister
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: outInterruptOnTargetDeathRegister
			Type: System.String
			Default Value: 
		Parameter 4:
			Name: outCooldownRegister
			Type: System.String
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x0103CED0
		Ram Offset 0x18103dad0
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x0103D1A0
		Ram Offset 0x18103dda0
		Virtual Method Slot: 5
