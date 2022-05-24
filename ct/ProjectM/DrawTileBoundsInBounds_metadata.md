Type: ProjectM.DrawTileBoundsInBounds:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IJobChunk

	Field: DrawAtY
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: WorldTileBoundsType
		Type: Unity.Entities.ComponentTypeHandle`1<ProjectM.TileBounds>
		Offset in Defining Type: 0x4
		Has Default: False

	Field: EntityType
		Type: Unity.Entities.EntityTypeHandle
		Offset in Defining Type: 0x14
		Has Default: False

	Field: Bounds
		Type: ProjectM.BoundsMinMax
		Offset in Defining Type: 0x18
		Has Default: False

	Field: EntitiesWithinBounds
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x28
		Has Default: False

	Method: Execute:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02435270
		Ram Offset 0x182436470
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