Type: ProjectM.MapCollision:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: Radius
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: CollidesAgainstMapFlags
		Type: ProjectM.Tiles.MapCollisionFlags
		Offset in Defining Type: 0x4
		Has Default: False

	Field: IsActive
		Type: ProjectM.ModifiableBool
		Offset in Defining Type: 0x6
		Has Default: False

	Field: FlyOnly
		Type: ProjectM.ModifiableBool
		Offset in Defining Type: 0xA
		Has Default: False

	Field: Result
		Type: ProjectM.MapCollisionResult
		Offset in Defining Type: 0x10
		Has Default: False
