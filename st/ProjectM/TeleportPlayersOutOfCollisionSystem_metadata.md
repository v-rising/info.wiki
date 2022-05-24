Type: ProjectM.TeleportPlayersOutOfCollisionSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.TeleportPlayersOutOfCollisionSystem/<>c__DisplayClass4_0
		ProjectM.TeleportPlayersOutOfCollisionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _TilePolygons
		Type: ProjectM.Tiles.TileMapCollisionMath/TilePolygons
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x70
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04BBCA70
		Ram Offset 0x184bbd670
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
		File Offset 0x04BBCB00
		Ram Offset 0x184bbd700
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
		File Offset 0x04BBCA40
		Ram Offset 0x184bbd640
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04BBCE60
		Ram Offset 0x184bbda60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 