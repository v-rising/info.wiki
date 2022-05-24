Type: ProjectM.CastleBuilding.CastleBuildingWorkstationsSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.CastleBuilding.CastleBuildingWorkstationsSystem/HandleAddedWorkstationsEventsJob
		ProjectM.CastleBuilding.CastleBuildingWorkstationsSystem/HandleRemovedWorkstationsEventsJob
		ProjectM.CastleBuilding.CastleBuildingWorkstationsSystem/HandleMovedWorkstationsEventsJob
		ProjectM.CastleBuilding.CastleBuildingWorkstationsSystem/HandleAddedFloorsEventsJob
		ProjectM.CastleBuilding.CastleBuildingWorkstationsSystem/HandleMovedFloorsEventsJob
		ProjectM.CastleBuilding.CastleBuildingWorkstationsSystem/HandleRoomEventsJob
		ProjectM.CastleBuilding.CastleBuildingWorkstationsSystem/RecalculateWorkstationLevelJob

	Field: _TileModelSpatialLookupMap
		Type: ProjectM.Tiles.TileModelSpatialLookupMap
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _WorkstationsWithNoConnection
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _AddedFloorsQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _MovedFloorsQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _AddedWorkstationsQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _MovedWorkstationsQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _RemovedWorkstationsQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _HandleRoomEventsQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _RecalculateWorkstationLevelQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x90
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04BE0910
		Ram Offset 0x184be1510
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04BE0E80
		Ram Offset 0x184be1a80
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04BE0EC0
		Ram Offset 0x184be1ac0
		Virtual Method Slot: 13

	Method: AddWorkstationEntity:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04BE0840
		Ram Offset 0x184be1440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.CastleBuilding.CastleRoomWorkstationsBuffer>
			Default Value: 
		Parameter 1:
			Name: workstationEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryConnectWorkstationsWithNoConnection:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BE1F70
		Ram Offset 0x184be2b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: floorEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: workstationsWithNoConnection
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: getTilePosition
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition>
			Default Value: 
		Parameter 3:
			Name: getCollisionTag
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileCollisionTag>
			Default Value: 
		Parameter 4:
			Name: getTileBounds
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileBounds>
			Default Value: 
		Parameter 5:
			Name: getCastleRoomConnection
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleRoomConnection>
			Default Value: 
		Parameter 6:
			Name: getRoomWorkstationsBuffer
			Type: Unity.Entities.BufferFromEntity`1<ProjectM.CastleBuilding.CastleRoomWorkstationsBuffer>
			Default Value: 
		Parameter 7:
			Name: commandBuffer
			Type: Unity.Entities.EntityCommandBuffer
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
