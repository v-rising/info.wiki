Type: ProjectM.Network.InputCommandState:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: Translation
		Type: Unity.Transforms.Translation
		Offset in Defining Type: 0x0
		Has Default: False

	Field: LastTranslation
		Type: ProjectM.LastTranslation
		Offset in Defining Type: 0xC
		Has Default: False

	Field: Velocity
		Type: ProjectM.Velocity
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Rotation
		Type: Unity.Transforms.Rotation
		Offset in Defining Type: 0x24
		Has Default: False

	Field: EntityAimData
		Type: ProjectM.EntityAimData
		Offset in Defining Type: 0x34
		Has Default: False

	Field: MoveVelocity
		Type: ProjectM.MoveVelocity
		Offset in Defining Type: 0x58
		Has Default: False

	Field: ControllerEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x5C
		Has Default: False
