Type: ProjectM.Pathfinding.WorldRoadGraphSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Pathfinding.WorldRoadGraphSystem/RoadGraphInitialized
		ProjectM.Pathfinding.WorldRoadGraphSystem/<>c__DisplayClass7_0
		ProjectM.Pathfinding.WorldRoadGraphSystem/ProjectM.Pathfinding.<>c__DisplayClass_RebuildWorldRoadGraph

	Field: _WorldRoadGraph
		Type: ProjectM.Terrain.WorldRoadGraph
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _WorldSetupQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>RebuildWorldRoadGraph_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _SingletonEntityQuery_WorldAssetSingleton_11
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Method: TryGetWorldRoadGraph:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01CF9D20
		Ram Offset 0x181cfaf20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldRoadGraph
			Type: ProjectM.Terrain.WorldRoadGraph
			Default Value: 
	Method: TryGetBusStopPosition:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01CF9CE0
		Ram Offset 0x181cfaee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: busStopId
			Type: ProjectM.Terrain.BusStopId
			Default Value: 
		Parameter 1:
			Name: worldPos
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01CF99A0
		Ram Offset 0x181cfaba0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01CF9A90
		Ram Offset 0x181cfac90
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01CF9AB0
		Ram Offset 0x181cfacb0
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01CF9830
		Ram Offset 0x181cfaa30
		Virtual Method Slot: 4

	Method: Initialize$<>c__DisplayClass_RebuildWorldRoadGraph_RunWithoutJobSystem_000010B5$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CF97E0
		Ram Offset 0x181cfa9e0
		Virtual Method Slot: 65535
