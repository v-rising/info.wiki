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
		File Offset 0x011AC2F0
		Ram Offset 0x1811acef0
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
		File Offset 0x011AC480
		Ram Offset 0x1811ad080
		Virtual Method Slot: 13

	Method: TryFindLandingPosition:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01B57A90
		Ram Offset 0x181b58690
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
		File Offset 0x011AC1C0
		Ram Offset 0x1811acdc0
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
		File Offset 0x01B57490
		Ram Offset 0x181b58090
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
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x011AC2C0
		Ram Offset 0x1811acec0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForJumpFromCliffsTriggerJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x011ACA50
		Ram Offset 0x1811ad650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 