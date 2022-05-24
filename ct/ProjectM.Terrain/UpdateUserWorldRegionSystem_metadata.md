Type: ProjectM.Terrain.UpdateUserWorldRegionSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Terrain.UpdateUserWorldRegionSystem/MapRegionCache
		ProjectM.Terrain.UpdateUserWorldRegionSystem/<>c__DisplayClass7_0
		ProjectM.Terrain.UpdateUserWorldRegionSystem/<>c__DisplayClass7_1
		ProjectM.Terrain.UpdateUserWorldRegionSystem/ProjectM.Terrain.<>c__DisplayClass_BuildMapRegionCache
		ProjectM.Terrain.UpdateUserWorldRegionSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateUsersCurrentMapRegions

	Field: _MapRegionsQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _UserQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _MapRegionsInitialized
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _MapRegionCache
		Type: Unity.Collections.NativeArray`1<ProjectM.Terrain.UpdateUserWorldRegionSystem/MapRegionCache>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>BuildMapRegionCache_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>BuildMapRegionCache_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>UpdateUsersCurrentMapRegions_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>UpdateUsersCurrentMapRegions_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x78
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02A30060
		Ram Offset 0x182a31260
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02A30150
		Ram Offset 0x182a31350
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02A301C0
		Ram Offset 0x182a313c0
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
		File Offset 0x02A2FD20
		Ram Offset 0x182a30f20
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForBuildMapRegionCache_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02A30530
		Ram Offset 0x182a31730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateUsersCurrentMapRegions_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02A306C0
		Ram Offset 0x182a318c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_BuildMapRegionCache_RunWithoutJobSystem_000001F3$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02A2FC80
		Ram Offset 0x182a30e80
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_UpdateUsersCurrentMapRegions_RunWithoutJobSystem_000001FC$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02A2FCD0
		Ram Offset 0x182a30ed0
		Virtual Method Slot: 65535
