Type: ProjectM.UI.ReservedEnemyTeamSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UI.ReservedEnemyTeamSystem/ReservedEnemyColorIndex
		ProjectM.UI.ReservedEnemyTeamSystem/<>c__DisplayClass5_0
		ProjectM.UI.ReservedEnemyTeamSystem/ProjectM.UI.<>c__DisplayClass_ReservedEnemyColorIndex
		ProjectM.UI.ReservedEnemyTeamSystem/ProjectM.UI.<>c__DisplayClass_UnreservedEnemyColorIndex

	Field: _ReservedEnemyColorIndexArray
		Type: Unity.Collections.NativeArray`1<ProjectM.UI.ReservedEnemyTeamSystem/ReservedEnemyColorIndex>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _CachedTeamsChecked
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>ReservedEnemyColorIndex_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>ReservedEnemyColorIndex_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>UnreservedEnemyColorIndex_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x50
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00F1F1B0
		Ram Offset 0x180f1fdb0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00F1F250
		Ram Offset 0x180f1fe50
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00F1F2B0
		Ram Offset 0x180f1feb0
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
		File Offset 0x00F1EFE0
		Ram Offset 0x180f1fbe0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForReservedEnemyColorIndex_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00F1F5C0
		Ram Offset 0x180f201c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_ReservedEnemyColorIndex_RunWithoutJobSystem_000003CE$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F1EF40
		Ram Offset 0x180f1fb40
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_UnreservedEnemyColorIndex_RunWithoutJobSystem_000003D6$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F1EF90
		Ram Offset 0x180f1fb90
		Virtual Method Slot: 65535
