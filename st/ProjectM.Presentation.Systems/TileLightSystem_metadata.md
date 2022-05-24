Type: ProjectM.Presentation.TileLightSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Presentation.TileLightSystem/<>c__DisplayClass2_0
		ProjectM.Presentation.TileLightSystem/<>c
		ProjectM.Presentation.TileLightSystem/ProjectM.Presentation.<>c__DisplayClass_CopyTiles
		ProjectM.Presentation.TileLightSystem/ProjectM.Presentation.<>c__DisplayClass_Calculate

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>CopyTiles_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>CopyTiles_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>Calculate_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>Calculate_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00AC4A40
		Ram Offset 0x180ac5640
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00AC4AA0
		Ram Offset 0x180ac56a0
		Virtual Method Slot: 13

	Method: GetTileRectangleStartTile:
		Accessibility: Private
		Return Type: Unity.Mathematics.int2
		File Offset 0x00AC4490
		Ram Offset 0x180ac5090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: rectangleSize
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00AC45A0
		Ram Offset 0x180ac51a0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForCopyTiles_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00AC4FB0
		Ram Offset 0x180ac5bb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCalculate_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00AC4DE0
		Ram Offset 0x180ac59e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_CopyTiles_RunWithoutJobSystem_00000222$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00AC4550
		Ram Offset 0x180ac5150
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_Calculate_RunWithoutJobSystem_00000229$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00AC4500
		Ram Offset 0x180ac5100
		Virtual Method Slot: 65535
