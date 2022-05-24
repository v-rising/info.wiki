Type: ProjectM.Terrain.MapZoneDebugSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Terrain.MapZoneDebugSystem/<>c__DisplayClass2_0
		ProjectM.Terrain.MapZoneDebugSystem/<>c
		ProjectM.Terrain.MapZoneDebugSystem/ProjectM.Terrain.<>c__DisplayClass_GetMapZoneForWorldPos_LambdaJob0
		ProjectM.Terrain.MapZoneDebugSystem/ProjectM.Terrain.<>c__DisplayClass_DrawMapZones_LambdaJob0

	Field: <>GetMapZoneForWorldPos_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>GetMapZoneForWorldPos_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>DrawMapZones_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>DrawMapZones_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _SingletonEntityQuery_MapZoneDebugEnabled_6
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _SingletonEntityQuery_LocalCharacter_7
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00DB9CF0
		Ram Offset 0x180dba8f0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00DB9D30
		Ram Offset 0x180dba930
		Virtual Method Slot: 13

	Method: GetMapZoneForWorldPos:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x00DB9510
		Ram Offset 0x180dba110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldPos
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: mapZoneId
			Type: ProjectM.Terrain.MapZoneId
			Default Value: 
	Method: DrawMapZones:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DB93C0
		Ram Offset 0x180db9fc0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00DB97A0
		Ram Offset 0x180dba3a0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForGetMapZoneForWorldPos_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00DBA180
		Ram Offset 0x180dbad80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForDrawMapZones_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00DB9FF0
		Ram Offset 0x180dbabf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_GetMapZoneForWorldPos_LambdaJob0_RunWithoutJobSystem_00000F72$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DB9750
		Ram Offset 0x180dba350
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_DrawMapZones_LambdaJob0_RunWithoutJobSystem_00000F79$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DB9700
		Ram Offset 0x180dba300
		Virtual Method Slot: 65535
