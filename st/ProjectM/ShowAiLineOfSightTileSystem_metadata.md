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
		File Offset 0x048DE940
		Ram Offset 0x1848df540
		Virtual Method Slot: 14

	Method: OnUpdateDrawGridSystem:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x048DEA30
		Ram Offset 0x1848df630
		Virtual Method Slot: 16

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048DECD0
		Ram Offset 0x1848df8d0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x048DE9F0
		Ram Offset 0x1848df5f0
		Virtual Method Slot: 4
