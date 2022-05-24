Type: ProjectM.ShowTileCollisionHistorySystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.ShowTileCollisionHistorySystem/ShowTileCollisionHistoryActive
		ProjectM.ShowTileCollisionHistorySystem/<>c__DisplayClass6_0
		ProjectM.ShowTileCollisionHistorySystem/ProjectM.<>c__DisplayClass_ShowTileCollisionHistory

	Field: _NewPreviewQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _CleanupPreviewQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _WorldFrame
		Type: SingletonAccessor`1<ProjectM.WorldFrame>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>ShowTileCollisionHistory_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E21D10
		Ram Offset 0x181e22f10
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E21EC0
		Ram Offset 0x181e230c0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E21F00
		Ram Offset 0x181e23100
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
		File Offset 0x01E21CE0
		Ram Offset 0x181e22ee0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForShowTileCollisionHistory_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01E224E0
		Ram Offset 0x181e236e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 