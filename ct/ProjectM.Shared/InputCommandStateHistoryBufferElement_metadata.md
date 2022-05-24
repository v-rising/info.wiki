Type: ProjectM.Network.InputCommandStateHistoryBufferElement:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData

	Field: Frame
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: MovementSpeed
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: CanMove
		Type: System.Boolean
		Offset in Defining Type: 0x8
		Has Default: False

	Field: HasMapCollision
		Type: System.Boolean
		Offset in Defining Type: 0x9
		Has Default: False

	Field: HasDynamicCollision
		Type: System.Boolean
		Offset in Defining Type: 0xA
		Has Default: False

	Field: IsMounted
		Type: System.Boolean
		Offset in Defining Type: 0xB
		Has Default: False

	Field: MountMaxSpeed
		Type: System.Single
		Offset in Defining Type: 0xC
		Has Default: False

	Field: Rotation
		Type: ProjectM.Network.CommandRotationInput
		Offset in Defining Type: 0x10
		Has Default: False

	Field: AbilityMovement
		Type: ProjectM.Network.AbilityMovementData
		Offset in Defining Type: 0x30
		Has Default: False

	Field: IsDead
		Type: System.Boolean
		Offset in Defining Type: 0x80
		Has Default: False
