Type: ProjectM.JumpFromCliffsHUDCheckSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.JumpFromCliffsHUDCheckSystem/<>c__DisplayClass5_0
		ProjectM.JumpFromCliffsHUDCheckSystem/ProjectM.<>c__DisplayClass_JumpFromCliffsHUDCheck
		ProjectM.JumpFromCliffsHUDCheckSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1

	Field: _TilePolygons
		Type: ProjectM.Tiles.TileMapCollisionMath/TilePolygons
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _DefaultHeight
		Type: ProjectM.Terrain.ChunkGameplayHeights
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <>JumpFromCliffsHUDCheck_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <>JumpFromCliffsHUDCheck_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x90
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xA0
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02A776E0
		Ram Offset 0x182a788e0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x022A3540
		Ram Offset 0x1822a4740
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02A77790
		Ram Offset 0x182a78990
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
		File Offset 0x02A77270
		Ram Offset 0x182a78470
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForJumpFromCliffsHUDCheck_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02A780F0
		Ram Offset 0x182a792f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02A78280
		Ram Offset 0x182a79480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_JumpFromCliffsHUDCheck_RunWithoutJobSystem_0000009D$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02A771D0
		Ram Offset 0x182a783d0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_000000A6$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02A77220
		Ram Offset 0x182a78420
		Virtual Method Slot: 65535
