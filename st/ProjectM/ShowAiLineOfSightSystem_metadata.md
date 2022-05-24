Type: ProjectM.ShowAiLineOfSightSystem:
	Base Class: 
		ProjectM.DrawTileGridSystem`2<ProjectM.ShowAiLineOfSight,ProjectM.ShowAiLineOfSightSystem/GridIsActive>

	Interfaces:

	Nested Types:
		ProjectM.ShowAiLineOfSightSystem/GridIsActive
		ProjectM.ShowAiLineOfSightSystem/ShowAiLineOfSightJob

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _DrawQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA0
		Has Default: False

	Method: OnCreateDrawGridSystem:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x048DE570
		Ram Offset 0x1848df170
		Virtual Method Slot: 14

	Method: OnUpdateDrawGridSystem:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x048DE660
		Ram Offset 0x1848df260
		Virtual Method Slot: 16

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048DE900
		Ram Offset 0x1848df500
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x048DE620
		Ram Offset 0x1848df220
		Virtual Method Slot: 4
