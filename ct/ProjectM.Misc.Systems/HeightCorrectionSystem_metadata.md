Type: ProjectM.HeightCorrectionSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.HeightCorrectionSystem/<>c__DisplayClass8_0
		ProjectM.HeightCorrectionSystem/<>c__DisplayClass8_1
		ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_WriteHeightTile
		ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_SnapToHeight
		ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_FallToHeight
		ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_FlyToHeight

	Field: _CollisionSystem
		Type: ProjectM.CollisionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ServerDebugSettings
		Type: SingletonAccessor`1<ProjectM.SyncedServerDebugSettings>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _CurveCollection
		Type: ProjectM.CurveCollectionSystem
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _DefaultHeight
		Type: ProjectM.Terrain.ChunkGameplayHeights
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _TileHeights
		Type: Unity.Collections.NativeArray`1<ProjectM.Terrain.ChunkGameplayHeights>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>WriteHeightTile_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <>WriteHeightTile_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>SnapToHeight_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <>FallToHeight_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <>FlyToHeight_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x90
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02A76120
		Ram Offset 0x182a77320
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02A76280
		Ram Offset 0x182a77480
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02A762E0
		Ram Offset 0x182a774e0
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02A75D00
		Ram Offset 0x182a76f00
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForWriteHeightTile_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02A77040
		Ram Offset 0x182a78240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForSnapToHeight_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02A76E70
		Ram Offset 0x182a78070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForFallToHeight_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02A76A40
		Ram Offset 0x182a77c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForFlyToHeight_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02A76C70
		Ram Offset 0x182a77e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_WriteHeightTile_RunWithoutJobSystem_0000004D$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02A75CB0
		Ram Offset 0x182a76eb0
		Virtual Method Slot: 65535
