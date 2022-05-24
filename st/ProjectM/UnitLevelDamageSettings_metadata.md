Type: ProjectM.UnitLevelDamageSettings:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData

	Field: LevelDiff
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: IncomingDamageModifier
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: OutgoingDamageModifier
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Method: Lerp:
		Accessibility: Public
		Return Type: ProjectM.UnitLevelDamageSettings
		File Offset 0x04787800
		Ram Offset 0x184788400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: from
			Type: ProjectM.UnitLevelDamageSettings
			Default Value: 
		Parameter 1:
			Name: to
			Type: ProjectM.UnitLevelDamageSettings
			Default Value: 
		Parameter 2:
			Name: s
			Type: System.Single
			Default Value: 