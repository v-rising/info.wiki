Type: ProjectM.Terrain.BatchedFluffSegmentData:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: TerrainChunk
		Type: ProjectM.Terrain.TerrainChunk
		Offset in Defining Type: 0x0
		Has Default: False

	Field: SegmentExtendBounds
		Type: ProjectM.BoundsMinMax
		Offset in Defining Type: 0x8
		Has Default: False

	Field: SegmentRootBounds
		Type: ProjectM.BoundsMinMax
		Offset in Defining Type: 0x18
		Has Default: False

	Field: InstanceRootBounds
		Type: ProjectM.BoundsMinMax
		Offset in Defining Type: 0x28
		Has Default: False

	Field: InstanceExtendBounds
		Type: ProjectM.BoundsMinMax
		Offset in Defining Type: 0x38
		Has Default: False
