Type: ProjectM.DrawTileGridJob`1:
	Base Class: 
		System.ValueType

	Interfaces:

	Nested Types:
		ProjectM.DrawTileGridJob`1/Chunk
		ProjectM.DrawTileGridJob`1/Instance
		ProjectM.DrawTileGridJob`1/TerrainChunkIntersection

	Field: ShowGridDataType
		Type: Unity.Entities.ComponentTypeHandle`1<TShowGridComponent>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: TranslationType
		Type: Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Translation>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: DrawGridType
		Type: Unity.Entities.ComponentTypeHandle`1<ProjectM.DrawGrid>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ColorBufferType
		Type: Unity.Entities.BufferTypeHandle`1<ProjectM.DrawGridBuffer>
		Offset in Defining Type: 0x0
		Has Default: False

	Method: GetRequiredComponentTypes:
		Accessibility: Public
		Return Type: Unity.Entities.ComponentType[]
		File Offset 0x0500D420
		Ram Offset 0x18500e620
		Virtual Method Slot: 65535

	Method: CreateJobData:
		Accessibility: Public
		Return Type: ProjectM.DrawTileGridJob`1<TShowGridComponent>
		File Offset 0x0500D000
		Ram Offset 0x18500e200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: Unity.Entities.SystemBase
			Default Value: 
	Method: GetChunk:
		Accessibility: Public
		Return Type: ProjectM.DrawTileGridJob`1/Chunk<TShowGridComponent>
		File Offset 0x032BAEF0
		Ram Offset 0x1832bc0f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunk
			Type: Unity.Entities.ArchetypeChunk
			Default Value: 