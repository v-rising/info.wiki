Type: ProjectM.ApplyDecayOrRegenJob:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IJobChunk

	Field: GetPylonstation
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Pylonstation>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: GetHealth
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Health>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: GetDecayAndRegen
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleDecayAndRegen>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: CastleHeartConnectionType
		Type: Unity.Entities.ComponentTypeHandle`1<ProjectM.CastleBuilding.CastleHeartConnection>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: GetEditableTile
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.EditableTileModel>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: EntityType
		Type: Unity.Entities.EntityTypeHandle
		Offset in Defining Type: 0x90
		Has Default: False

	Field: DecayModifier
		Type: System.Single
		Offset in Defining Type: 0x94
		Has Default: False

	Field: CompleteRemaining
		Type: System.Boolean
		Offset in Defining Type: 0x98
		Has Default: False

	Field: healthChangeCommandBuffer
		Type: EntityCommandBufferSafe
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: ChunkRange
		Type: ProjectM.ChunkRangeNoWrap
		Offset in Defining Type: 0xB0
		Has Default: False

	Method: Execute:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C95230
		Ram Offset 0x182c96430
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