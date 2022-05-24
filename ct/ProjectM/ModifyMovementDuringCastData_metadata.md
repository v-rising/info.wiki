Type: ProjectM.ModifyMovementDuringCastData:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: MovementSpeedMultiplier
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: InDuration
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: Duration
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: OutDuration
		Type: System.Single
		Offset in Defining Type: 0xC
		Has Default: False

	Method: get_TotalDuration:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x035C6FE0
		Ram Offset 0x1835c81e0
		Virtual Method Slot: 65535

	Method: Evaluate:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x035C6EE0
		Ram Offset 0x1835c80e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: baseValue
			Type: System.Single
			Default Value: 