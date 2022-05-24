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
		File Offset 0x02745F70
		Ram Offset 0x182747170
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02746010
		Ram Offset 0x182747210
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02746070
		Ram Offset 0x182747270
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
		File Offset 0x02745DA0
		Ram Offset 0x182746fa0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForReservedEnemyColorIndex_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02746380
		Ram Offset 0x182747580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_ReservedEnemyColorIndex_RunWithoutJobSystem_000003CE$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02745D00
		Ram Offset 0x182746f00
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_UnreservedEnemyColorIndex_RunWithoutJobSystem_000003D6$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02745D50
		Ram Offset 0x182746f50
		Virtual Method Slot: 65535
