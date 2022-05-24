Type: ProjectM.DropItemAroundPosition:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: ItemHash
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Amount
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: Position
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x8
		Has Default: False

	Field: ItemEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x14
		Has Default: False

	Field: MinRange
		Type: System.Nullable`1<System.Single>
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: MaxRange
		Type: System.Nullable`1<System.Single>
		Offset in Defining Type: 0x24
		Has Default: False

	Field: Direction
		Type: System.Nullable`1<Unity.Mathematics.float2>
		Offset in Defining Type: 0x2C
		Has Default: False
