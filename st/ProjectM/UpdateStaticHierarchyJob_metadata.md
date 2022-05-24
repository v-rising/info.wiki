Type: ProjectM.UpdateStaticHierarchyJob:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IJobChunk

	Field: UpdatePreviousMatrix
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: EntityType
		Type: Unity.Entities.EntityTypeHandle
		Offset in Defining Type: 0x4
		Has Default: False

	Field: StaticHierarchyBufferType
		Type: Unity.Entities.BufferTypeHandle`1<ProjectM.StaticHierarchyBuffer>
		Offset in Defining Type: 0x8
		Has Default: False

	Field: StaticHierarchyDataType
		Type: Unity.Entities.ComponentTypeHandle`1<ProjectM.StaticHierarchyData>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: GetLocalToWorld
		Type: Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.LocalToWorld>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: GetMatrixPreviousM
		Type: Unity.Entities.ComponentDataFromEntity`1<Unity.Rendering.BuiltinMaterialPropertyUnity_MatrixPreviousM>
		Offset in Defining Type: 0x48
		Has Default: False

	Method: Execute:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A82AB0
		Ram Offset 0x184a836b0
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