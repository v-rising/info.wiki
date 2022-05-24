Type: ProjectM.JumpFromCliffsTriggerSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.JumpFromCliffsTriggerSystem/<>c__DisplayClass8_0
		ProjectM.JumpFromCliffsTriggerSystem/ProjectM.<>c__DisplayClass_JumpFromCliffsTriggerJob

	Field: _TilePolygons
		Type: ProjectM.Tiles.TileMapCollisionMath/TilePolygons
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _SpawnBarrier
		Type: ProjectM.SpawnBarrier
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _DestroyBarrier
		Type: ProjectM.DestroyBarrier
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _CollisionSystem
		Type: ProjectM.CollisionSystem
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <>JumpFromCliffsTriggerJob_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x90
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02A797E0
		Ram Offset 0x182a7a9e0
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
		File Offset 0x02A79970
		Ram Offset 0x182a7ab70
		Virtual Method Slot: 13

	Method: TryFindLandingPosition:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x039D10B0
		Ram Offset 0x1839d22b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: startPosition
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: startHeight
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: dir
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 3:
			Name: speed
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: jumpFromCliffsTravelBuff
			Type: ProjectM.JumpFromCliffsTravelBuff
			Default Value: 
		Parameter 5:
			Name: mapCollision
			Type: ProjectM.MapCollision
			Default Value: 
		Parameter 6:
			Name: mapData
			Type: TMapData
			Default Value: 
		Parameter 7:
			Name: result
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: Angle:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x02A796B0
		Ram Offset 0x182a7a8b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: from
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: to
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: IsValidLandingPosition:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x039D0AB0
		Ram Offset 0x1839d1cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mapData
			Type: TMapData
			Default Value: 
		Parameter 1:
			Name: position
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 2:
			Name: mapCollision
			Type: ProjectM.MapCollision
			Default Value: 
		Parameter 3:
			Name: fromPosition
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 4:
			Name: fromHeight
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: speed
			Type: System.Single
			Default Value: 
		Parameter 6:
			Name: jumpFromCliffsTravelBuff
			Type: ProjectM.JumpFromCliffsTravelBuff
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
		File Offset 0x02A797B0
		Ram Offset 0x182a7a9b0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForJumpFromCliffsTriggerJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02A79F40
		Ram Offset 0x182a7b140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 