Type: ProjectM.MapCollisionSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.MapCollisionSystem/<>c__DisplayClass5_0
		ProjectM.MapCollisionSystem/ProjectM.<>c__DisplayClass_MapCollisionJob_NonUnits
		ProjectM.MapCollisionSystem/ProjectM.<>c__DisplayClass_MapCollisionJob_Units

	Field: _TilePolygons
		Type: ProjectM.Tiles.TileMapCollisionMath/TilePolygons
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _IsClient
		Type: System.Boolean
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <>MapCollisionJob_NonUnits_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <>MapCollisionJob_NonUnits_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <>MapCollisionJob_Units_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x90
		Has Default: False

	Field: <>MapCollisionJob_Units_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xA0
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02EFB550
		Ram Offset 0x182efc750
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
		File Offset 0x02EFB600
		Ram Offset 0x182efc800
		Virtual Method Slot: 13

	Method: ExecuteJob:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02EFAE60
		Ram Offset 0x182efc060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: lastPosition
			Type: ProjectM.LastTranslation
			Default Value: 
		Parameter 2:
			Name: position
			Type: Unity.Transforms.Translation
			Default Value: 
		Parameter 3:
			Name: mapCollision
			Type: ProjectM.MapCollision
			Default Value: 
		Parameter 4:
			Name: mapData
			Type: ProjectM.Tiles.TileMapCollisionMath/MapData
			Default Value: 
		Parameter 5:
			Name: useTriangles
			Type: System.Boolean
			Default Value: 
		Parameter 6:
			Name: getPrefabGUID
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID>
			Default Value: 
		Parameter 7:
			Name: isClient
			Type: System.Boolean
			Default Value: 
		Parameter 8:
			Name: getIsSpellControlled
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.IsSpellControlled>
			Default Value: 
		Parameter 9:
			Name: getNetworkInterpolated_Client
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.NetworkInterpolated_Client>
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
		File Offset 0x02EFB370
		Ram Offset 0x182efc570
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForMapCollisionJob_NonUnits_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02EFBB60
		Ram Offset 0x182efcd60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForMapCollisionJob_Units_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02EFBD60
		Ram Offset 0x182efcf60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_MapCollisionJob_NonUnits_RunWithoutJobSystem_00000E88$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EFB2D0
		Ram Offset 0x182efc4d0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_MapCollisionJob_Units_RunWithoutJobSystem_00000E91$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EFB320
		Ram Offset 0x182efc520
		Virtual Method Slot: 65535
