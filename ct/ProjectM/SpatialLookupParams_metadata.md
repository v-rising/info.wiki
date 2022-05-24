Type: ProjectM.Tiles.SpatialLookupParams:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: LookupMap
		Type: Unity.Collections.NativeMultiHashMap`2<ProjectM.Tiles.TileModelSpatialCell,ProjectM.Tiles.TileModelSpatialEntity>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: BoundsType
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileBounds>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: DestroyType
		Type: Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.DestroyTag>
		Offset in Defining Type: 0x30
		Has Default: False
