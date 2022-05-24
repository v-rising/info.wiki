Type: ProjectM.StaticTransformIndexLookup:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: TerrainChunks
		Type: ProjectM.Terrain.TerrainChunkLookup
		Offset in Defining Type: 0x0
		Has Default: False

	Field: TransformLookupFromChunk
		Type: Unity.Entities.BufferFromEntity`1<ProjectM.StaticTransformElement>
		Offset in Defining Type: 0x10
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.StaticTransformIndexLookup
		File Offset 0x022BD970
		Ram Offset 0x1822beb70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
		Parameter 1:
			Name: terrainChunks
			Type: ProjectM.Terrain.TerrainChunkLookup
			Default Value: 
	Method: TryFindTransform:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x022BDA00
		Ram Offset 0x1822bec00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: transformIndex
			Type: ProjectM.StaticTransformIndex
			Default Value: 
		Parameter 1:
			Name: staticTransform
			Type: ProjectM.StaticTransformElement
			Default Value: 