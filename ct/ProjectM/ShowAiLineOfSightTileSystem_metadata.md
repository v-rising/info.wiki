Type: ProjectM.ShowAiLineOfSightTileSystem:
	Base Class: 
		ProjectM.DrawTileGridSystem`2<ProjectM.ShowAiLineOfSightTiles,ProjectM.ShowAiLineOfSightTileSystem/GridIsActive>

	Interfaces:

	Nested Types:
		ProjectM.ShowAiLineOfSightTileSystem/GridIsActive
		ProjectM.ShowAiLineOfSightTileSystem/ShowAiLineOfSightTilesJob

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
		File Offset 0x02137D70
		Ram Offset 0x182138f70
		Virtual Method Slot: 14

	Method: OnUpdateDrawGridSystem:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02137E60
		Ram Offset 0x182139060
		Virtual Method Slot: 16

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02138100
		Ram Offset 0x182139300
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02137E20
		Ram Offset 0x182139020
		Virtual Method Slot: 4
