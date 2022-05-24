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
		File Offset 0x02593690
		Ram Offset 0x182594890
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x025936D0
		Ram Offset 0x1825948d0
		Virtual Method Slot: 13

	Method: GetMapZoneForWorldPos:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x02592EB0
		Ram Offset 0x1825940b0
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
		File Offset 0x02592D60
		Ram Offset 0x182593f60
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02593140
		Ram Offset 0x182594340
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForGetMapZoneForWorldPos_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02593B20
		Ram Offset 0x182594d20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForDrawMapZones_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02593990
		Ram Offset 0x182594b90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_GetMapZoneForWorldPos_LambdaJob0_RunWithoutJobSystem_00000F72$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025930F0
		Ram Offset 0x1825942f0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_DrawMapZones_LambdaJob0_RunWithoutJobSystem_00000F79$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025930A0
		Ram Offset 0x1825942a0
		Virtual Method Slot: 65535
