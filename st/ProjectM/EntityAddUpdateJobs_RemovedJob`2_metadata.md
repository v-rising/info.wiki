Type: ProjectM.EntityAddUpdateJobs_RemovedJob`2:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IJobChunk

	Field: EntityType
		Type: Unity.Entities.EntityTypeHandle
		Offset in Defining Type: 0x0
		Has Default: False

	Field: EventDataType
		Type: Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/EventData<TComponent,TCompareComponent>>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: CommandBuffer
		Type: Unity.Entities.EntityCommandBuffer/ParallelWriter
		Offset in Defining Type: 0x0
		Has Default: False

	Field: RemovedEventArchetype
		Type: Unity.Entities.EntityArchetype
		Offset in Defining Type: 0x0
		Has Default: False

	Method: Execute:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010B5940
		Ram Offset 0x1810b6540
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