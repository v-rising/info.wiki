Type: ProjectM.UI.HUDEdgeSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UI.HUDEdgeSystem/<>c__DisplayClass9_0
		ProjectM.UI.HUDEdgeSystem/ProjectM.UI.<>c__DisplayClass_PullScreenEdgeIconData

	Field: _UIDataSystem
		Type: ProjectM.UI.UIDataSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _CollisionSystem
		Type: ProjectM.CollisionSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _CachedIcons
		Type: StunShared.UI.UI_Cache`1<ScreenEdgeIconEntry>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _Elements
		Type: Unity.Collections.NativeList`1<ScreenEdgeIconEntry/Data>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _CachedTeamsChecked
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>PullScreenEdgeIconData_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>PullScreenEdgeIconData_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x70
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02B8F1C0
		Ram Offset 0x182b903c0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02B8F350
		Ram Offset 0x182b90550
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02B8F3B0
		Ram Offset 0x182b905b0
		Virtual Method Slot: 13

	Method: GetTilePositionWithHeight:
		Accessibility: Private
		Return Type: Unity.Mathematics.float3
		File Offset 0x02B8EE70
		Ram Offset 0x182b90070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collisionWorld
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 1:
			Name: tileWorldPosition
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: TryGetPlayerChunk:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02B8FB90
		Ram Offset 0x182b90d90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: terrainChunkMetadatas
			Type: Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk, Unity.Entities.Entity>
			Default Value: 
		Parameter 1:
			Name: localUserPosition
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: zoneType
			Type: ProjectM.Terrain.WorldZone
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
		File Offset 0x02B8EF50
		Ram Offset 0x182b90150
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForPullScreenEdgeIconData_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02B8FD00
		Ram Offset 0x182b90f00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_PullScreenEdgeIconData_RunWithoutJobSystem_00000D86$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02B8EF00
		Ram Offset 0x182b90100
		Virtual Method Slot: 65535
