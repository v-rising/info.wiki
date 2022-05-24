Type: ProjectM.DynamicCollision:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: AgainstUnits
		Type: ProjectM.DynamicCollisionSettings
		Offset in Defining Type: 0x0
		Has Default: False

	Field: AgainstPlayers
		Type: ProjectM.DynamicCollisionSettings
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: Immobile
		Type: System.Boolean
		Offset in Defining Type: 0x58
		Has Default: False

	Field: NetworkMultiplier
		Type: System.Single
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: NetworkDirection
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0x60
		Has Default: False

	Field: IsActive
		Type: ProjectM.ModifiableBool
		Offset in Defining Type: 0x68
		Has Default: False

	Method: GetCollisionData:
		Accessibility: Public
		Return Type: ProjectM.DynamicCollisionSettings
		File Offset 0x024F57E0
		Ram Offset 0x1824f69e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: isPlayer
			Type: System.Boolean
			Default Value: 