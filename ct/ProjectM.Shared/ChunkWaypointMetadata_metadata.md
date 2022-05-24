Type: ProjectM.ChunkWaypointMetadata:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: WaypointGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x0
		Has Default: False

	Field: LocalChunkTRS
		Type: Unity.Mathematics.float4x4
		Offset in Defining Type: 0x4
		Has Default: False

	Field: TransformIndex
		Type: ProjectM.StaticTransformIndex
		Offset in Defining Type: 0x44
		Has Default: False
