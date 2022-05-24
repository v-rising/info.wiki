Type: ProjectM.CastleBuilding.CastleBuildingDeadCleanup:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.CastleBuilding.CastleBuildingDeadCleanup/<>c__DisplayClass6_0
		ProjectM.CastleBuilding.CastleBuildingDeadCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingWhenDead

	Static Field: LogDebug
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: False

	Field: _PlacementSystemData
		Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _SpawnBarrier
		Type: ProjectM.SpawnBarrier
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _DestroyBarrier
		Type: ProjectM.DestroyBarrier
		Offset in Defining Type: 0x98
		Has Default: False

	Field: <>CleanupCastleBuildingWhenDead_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: <>CleanupCastleBuildingWhenDead_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xB0
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02C9AAB0
		Ram Offset 0x182c9bcb0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02C9ABC0
		Ram Offset 0x182c9bdc0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02C9ABD0
		Ram Offset 0x182c9bdd0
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
		File Offset 0x02C9A810
		Ram Offset 0x182c9ba10
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForCleanupCastleBuildingWhenDead_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02C9ADF0
		Ram Offset 0x182c9bff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_CleanupCastleBuildingWhenDead_RunWithoutJobSystem_000000CD$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C9A7C0
		Ram Offset 0x182c9b9c0
		Virtual Method Slot: 65535
