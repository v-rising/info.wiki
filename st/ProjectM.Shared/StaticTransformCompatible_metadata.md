Type: ProjectM.StaticTransformCompatible:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: UseStaticTransform
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: StaticTransform
		Type: ProjectM.StaticTransformIndex
		Offset in Defining Type: 0x4
		Has Default: False

	Field: NonStaticTransform_Pos
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0x14
		Has Default: False

	Field: NonStaticTransform_Height
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: NonStaticTransform_Rotation
		Type: ProjectM.Tiles.TileRotation
		Offset in Defining Type: 0x20
		Has Default: False
