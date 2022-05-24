Type: ProjectM.AiMoveSpeeds:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: Walk
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Run
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: Circle
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: Return
		Type: System.Single
		Offset in Defining Type: 0xC
		Has Default: False

	Field: Variation
		Type: System.Single
		Offset in Defining Type: 0x10
		Has Default: False

	Method: Get:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x00FAF950
		Ram Offset 0x180fb0550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: withVariation
			Type: System.Boolean
			Default Value: 
	Method: Get:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00FAF9B0
		Ram Offset 0x180fb05b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: speed
			Type: ProjectM.AiMoveSpeed
			Default Value: 
		Parameter 1:
			Name: withVariation
			Type: System.Boolean
			Default Value: 