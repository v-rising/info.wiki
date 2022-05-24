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
		File Offset 0x04C268A0
		Ram Offset 0x184c274a0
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
		File Offset 0x04C26950
		Ram Offset 0x184c27550
		Virtual Method Slot: 13

	Method: ExecuteJob:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04C261B0
		Ram Offset 0x184c26db0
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
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x04C266C0
		Ram Offset 0x184c272c0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForMapCollisionJob_NonUnits_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04C26EB0
		Ram Offset 0x184c27ab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForMapCollisionJob_Units_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04C270B0
		Ram Offset 0x184c27cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_MapCollisionJob_NonUnits_RunWithoutJobSystem_00000E88$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C26620
		Ram Offset 0x184c27220
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_MapCollisionJob_Units_RunWithoutJobSystem_00000E91$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C26670
		Ram Offset 0x184c27270
		Virtual Method Slot: 65535
