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
		File Offset 0x04BDE970
		Ram Offset 0x184bdf570
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04BDEA80
		Ram Offset 0x184bdf680
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04BDEA90
		Ram Offset 0x184bdf690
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
		File Offset 0x04BDE6D0
		Ram Offset 0x184bdf2d0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForCleanupCastleBuildingWhenDead_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04BDECB0
		Ram Offset 0x184bdf8b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_CleanupCastleBuildingWhenDead_RunWithoutJobSystem_000000CD$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BDE680
		Ram Offset 0x184bdf280
		Virtual Method Slot: 65535
