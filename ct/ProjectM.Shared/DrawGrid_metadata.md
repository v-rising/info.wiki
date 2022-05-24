Type: ProjectM.DrawGrid:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: BoundsTileSpace
		Type: ProjectM.BoundsMinMax
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Position
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x10
		Has Default: False

	Field: FadeOutPosition
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: FadeOutRadius
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: CustomSettings
		Type: ProjectM.TileShaderSettings
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: HasCustomSettings
		Type: System.Boolean
		Offset in Defining Type: 0x58
		Has Default: False

	Field: UseFadeOut
		Type: System.Boolean
		Offset in Defining Type: 0x59
		Has Default: False

	Field: DisableGrid
		Type: System.Boolean
		Offset in Defining Type: 0x5A
		Has Default: False
