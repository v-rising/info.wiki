Type: ProjectM.Terrain.WorldLoadStartupTracker:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _LastStartupLogTime
		Type: System.DateTime
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _SystemCreateTime
		Type: System.DateTime
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _SceneLoadRequestQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _SingletonEntityQuery_WorldTypeSingleton_10
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00FEC740
		Ram Offset 0x180fed340
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00FEC860
		Ram Offset 0x180fed460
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
		File Offset 0x00FEC690
		Ram Offset 0x180fed290
		Virtual Method Slot: 4
