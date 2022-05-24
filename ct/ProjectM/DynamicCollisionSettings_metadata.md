Type: ProjectM.DynamicCollisionSettings:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: HardnessThreshold
		Type: ProjectM.ModifiableFloat
		Offset in Defining Type: 0x0
		Has Default: False

	Field: PushStrengthMin
		Type: ProjectM.ModifiableFloat
		Offset in Defining Type: 0xC
		Has Default: False

	Field: PushStrengthMax
		Type: ProjectM.ModifiableFloat
		Offset in Defining Type: 0x18
		Has Default: False

	Field: RadiusOverride
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: RadiusVariation
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Method: GetRadius:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x024F57C0
		Ram Offset 0x1824f69c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: defaultBaseRadius
			Type: System.Single
			Default Value: 