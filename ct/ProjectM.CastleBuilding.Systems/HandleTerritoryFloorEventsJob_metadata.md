Type: ProjectM.CastleBuilding.HandleTerritoryFloorEventsJob:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IJobChunk

	Field: EntitiesToSetMeshFor
		Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.TerritoryTile>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: MeshToSet
		Type: Unity.Collections.NativeList`1<System.Int32>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: DisableRenderingActionToSet
		Type: Unity.Collections.NativeList`1<System.Int32>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: TeamChecker
		Type: ProjectM.TeamChecker
		Offset in Defining Type: 0x30
		Has Default: False

	Field: EntityType
		Type: Unity.Entities.EntityTypeHandle
		Offset in Defining Type: 0x130
		Has Default: False

	Field: EntityEventType
		Type: Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>
		Offset in Defining Type: 0x134
		Has Default: False

	Field: GetEditableTileModel
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.EditableTileModel>
		Offset in Defining Type: 0x148
		Has Default: False

	Field: GetTilePosition
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition>
		Offset in Defining Type: 0x168
		Has Default: False

	Field: GetCastleFloor
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor>
		Offset in Defining Type: 0x188
		Has Default: False

	Field: GetPreviousCastleFloor
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloorPreviousData>
		Offset in Defining Type: 0x1A8
		Has Default: False

	Field: GetDisableRendering
		Type: Unity.Entities.ComponentDataFromEntity`1<Unity.Rendering.DisableRendering>
		Offset in Defining Type: 0x1C8
		Has Default: False

	Field: GetTerritoryTile
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.TerritoryTile>
		Offset in Defining Type: 0x1E8
		Has Default: False

	Field: CommandBuffer
		Type: Unity.Entities.EntityCommandBuffer
		Offset in Defining Type: 0x208
		Has Default: False

	Field: LocalPlayerEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x218
		Has Default: False

	Method: Execute:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C9F7E0
		Ram Offset 0x182ca09e0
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
	Method: HandleFloorAndNeighbours:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C9F8E0
		Ram Offset 0x182ca0ae0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: entityEvent
			Type: ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor, ProjectM.TilePosition>
			Default Value: 
	Method: HandleFloor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C9FBC0
		Ram Offset 0x182ca0dc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 