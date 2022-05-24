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
		File Offset 0x011AA1F0
		Ram Offset 0x1811aadf0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00B8EC80
		Ram Offset 0x180b8f880
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x011AA2A0
		Ram Offset 0x1811aaea0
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
		File Offset 0x011A9D80
		Ram Offset 0x1811aa980
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForJumpFromCliffsHUDCheck_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x011AAC00
		Ram Offset 0x1811ab800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x011AAD90
		Ram Offset 0x1811ab990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_JumpFromCliffsHUDCheck_RunWithoutJobSystem_0000009D$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011A9CE0
		Ram Offset 0x1811aa8e0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_000000A6$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011A9D30
		Ram Offset 0x1811aa930
		Virtual Method Slot: 65535
