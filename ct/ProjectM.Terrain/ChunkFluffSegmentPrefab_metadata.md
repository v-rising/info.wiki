Type: ProjectM.Terrain.ChunkFluffSegmentPrefab:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: FluffPrefab
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: SegmentData
		Type: ProjectM.Terrain.BatchedFluffSegmentData
		Offset in Defining Type: 0x8
		Has Default: False

	Field: EditorBrushIndex
		Type: System.Nullable`1<ProjectM.Terrain.SurfaceBrushIndex>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: PrefabName
		Type: Unity.Collections.FixedString64
		Offset in Defining Type: 0x52
		Has Default: False
