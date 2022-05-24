Type: ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/ExistingWallForFloor
		ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/MissingWallForFloor
		ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/HandleAddedFloorEventsJob
		ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/HandleRemovedFloorEventsJob
		ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/HandleMovedFloorEventsJob
		ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/HandleAddedWallEventsJob
		ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/HandleRemovedWallEventsJob
		ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/HandleMovedWallEventsJob
		ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/RoomScanFloorsJob
		ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/<>c__DisplayClass11_0
		ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: EnableDebugLogs
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _AddedWallsQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _MovedWallsQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _RemovedWallsQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _AddedFloorsQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _MovedFloorsQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _RemovedFloorsQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x98
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02C9BD70
		Ram Offset 0x182c9cf70
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02C9C1D0
		Ram Offset 0x182c9d3d0
		Virtual Method Slot: 13

	Method: HandleFloorEvents:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C9B440
		Ram Offset 0x182c9c640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: floorsScanQueue
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
	Method: HandleWallEvents:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C9B860
		Ram Offset 0x182c9ca60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: floorsScanQueue
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
	Method: AddNeighboursToQueue:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C9B140
		Ram Offset 0x182c9c340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: queue
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 1:
			Name: castleFloor
			Type: ProjectM.CastleBuilding.CastleFloor
			Default Value: 
	Method: AddNeighboursToQueue:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C9AFC0
		Ram Offset 0x182c9c1c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: queue
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 1:
			Name: castleWall
			Type: ProjectM.CastleBuilding.CastleWall
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02C9BB70
		Ram Offset 0x182c9cd70
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02C9C820
		Ram Offset 0x182c9da20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 