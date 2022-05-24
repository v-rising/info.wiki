Type: ProjectM.UpdateDynamicWorldVFXSpawnQueueJob:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IJobChunk

	Field: WorldVFXManagerIndexType
		Type: Unity.Entities.ComponentTypeHandle`1<ProjectM.WorldVFXSpawnManagerIndex>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: TranslationType
		Type: Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Translation>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: EntityType
		Type: Unity.Entities.EntityTypeHandle
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ChunkRange
		Type: ProjectM.ChunkRange
		Offset in Defining Type: 0x24
		Has Default: False

	Field: SpawnEventQueue
		Type: Unity.Collections.NativeList`1<ProjectM.DynamicWorldVFXSpawnEvent>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ReferencedManagers
		Type: Unity.Collections.NativeList`1<System.Int32>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: LocalPlayerPosition
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x50
		Has Default: False

	Field: MaxSpawnRangeSq
		Type: System.Single
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: ElapsedTime
		Type: System.Single
		Offset in Defining Type: 0x60
		Has Default: False

	Method: Execute:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DCC870
		Ram Offset 0x181dcda70
		Virtual Method Slot: 4

		Parameter 0:
			Name: chunk
			Type: Unity.Entities.ArchetypeChunk
			Default Value: 
		Parameter 1:
			Name: chunkIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: firstEntityIndex
			Type: System.Int32
			Default Value: 
	Method: DistSq:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x01DCC810
		Ram Offset 0x181dcda10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: point1
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: point2
			Type: Unity.Mathematics.float3
			Default Value: 