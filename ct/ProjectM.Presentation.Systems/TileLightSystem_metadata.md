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
		File Offset 0x021F1180
		Ram Offset 0x1821f2380
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x021F11E0
		Ram Offset 0x1821f23e0
		Virtual Method Slot: 13

	Method: GetTileRectangleStartTile:
		Accessibility: Private
		Return Type: Unity.Mathematics.int2
		File Offset 0x021F0BD0
		Ram Offset 0x1821f1dd0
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
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x021F0CE0
		Ram Offset 0x1821f1ee0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForCopyTiles_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x021F16F0
		Ram Offset 0x1821f28f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCalculate_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x021F1520
		Ram Offset 0x1821f2720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_CopyTiles_RunWithoutJobSystem_00000222$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x021F0C90
		Ram Offset 0x1821f1e90
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_Calculate_RunWithoutJobSystem_00000229$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x021F0C40
		Ram Offset 0x1821f1e40
		Virtual Method Slot: 65535
