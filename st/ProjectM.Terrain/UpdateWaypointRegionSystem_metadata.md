Type: ProjectM.Terrain.UpdateWaypointRegionSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Terrain.UpdateWaypointRegionSystem/WaypointRegionCache
		ProjectM.Terrain.UpdateWaypointRegionSystem/WaypointInPolygonCache
		ProjectM.Terrain.UpdateWaypointRegionSystem/<>c__DisplayClass11_0
		ProjectM.Terrain.UpdateWaypointRegionSystem/<>c__DisplayClass11_1
		ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_BuildWaypointsRegionCache
		ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_RebuildWaypointToPolygon
		ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateWaypointsMapRegions

	Field: _ChunkObjectManager
		Type: ProjectM.Terrain.ChunkObjectManager
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _BalanceSettings
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _WaypointRegionsQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _UserQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _MapRegionsInitialized
		Type: System.Boolean
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _WaypointRegionCache
		Type: Unity.Collections.NativeArray`1<ProjectM.Terrain.UpdateWaypointRegionSystem/WaypointRegionCache>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _WaypointInPolygonCache
		Type: Unity.Collections.NativeList`1<ProjectM.Terrain.UpdateWaypointRegionSystem/WaypointInPolygonCache>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>BuildWaypointsRegionCache_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <>BuildWaypointsRegionCache_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <>RebuildWaypointToPolygon_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x90
		Has Default: False

	Field: <>UpdateWaypointsMapRegions_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x98
		Has Default: False

	Field: <>UpdateWaypointsMapRegions_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xA8
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0111F9B0
		Ram Offset 0x1811205b0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0111FB40
		Ram Offset 0x181120740
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0111FBF0
		Ram Offset 0x1811207f0
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0111F5A0
		Ram Offset 0x1811201a0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForBuildWaypointsRegionCache_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x011202C0
		Ram Offset 0x181120ec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateWaypointsMapRegions_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01120450
		Ram Offset 0x181121050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_BuildWaypointsRegionCache_RunWithoutJobSystem_000001BF$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0111F4B0
		Ram Offset 0x1811200b0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RebuildWaypointToPolygon_RunWithoutJobSystem_000001C7$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0111F500
		Ram Offset 0x181120100
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_UpdateWaypointsMapRegions_RunWithoutJobSystem_000001CE$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0111F550
		Ram Offset 0x181120150
		Virtual Method Slot: 65535
