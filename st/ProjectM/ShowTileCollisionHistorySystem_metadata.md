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
		File Offset 0x047DC110
		Ram Offset 0x1847dcd10
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047DC2C0
		Ram Offset 0x1847dcec0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047DC300
		Ram Offset 0x1847dcf00
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x047DC0E0
		Ram Offset 0x1847dcce0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForShowTileCollisionHistory_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x047DC8E0
		Ram Offset 0x1847dd4e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 