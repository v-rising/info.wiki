Type: ProjectM.GameDataManager:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: GameDataInitialized
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _GameDataQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _LoadingSubSceneQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _RegisterPrefabQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _SingletonEntityQuery_WorldTypeSingleton_2
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04B1A380
		Ram Offset 0x184b1af80
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04B1A7A0
		Ram Offset 0x184b1b3a0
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
		File Offset 0x04B1A2D0
		Ram Offset 0x184b1aed0
		Virtual Method Slot: 4
