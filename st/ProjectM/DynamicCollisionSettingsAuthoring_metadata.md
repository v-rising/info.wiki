Type: ProjectM.DynamicCollisionSettingsAuthoring:
	Base Class: 
		System.Object

	Interfaces:

	Field: HardnessThreshold
		Type: System.Single
		Offset in Defining Type: 0x10
		Has Default: False

	Field: PushStrengthMin
		Type: System.Single
		Offset in Defining Type: 0x14
		Has Default: False

	Field: PushStrengthMax
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: RadiusOverride
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: RadiusVariation
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Method: ToRuntime:
		Accessibility: Public
		Return Type: ProjectM.DynamicCollisionSettings
		File Offset 0x04A2D140
		Ram Offset 0x184a2dd40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A2D260
		Ram Offset 0x184a2de60
		Virtual Method Slot: 65535
