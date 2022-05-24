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
		File Offset 0x021379A0
		Ram Offset 0x182138ba0
		Virtual Method Slot: 14

	Method: OnUpdateDrawGridSystem:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02137A90
		Ram Offset 0x182138c90
		Virtual Method Slot: 16

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02137D30
		Ram Offset 0x182138f30
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02137A50
		Ram Offset 0x182138c50
		Virtual Method Slot: 4
