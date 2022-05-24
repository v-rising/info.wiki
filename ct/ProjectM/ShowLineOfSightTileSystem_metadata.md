Type: ProjectM.ShowLineOfSightTileSystem:
	Base Class: 
		ProjectM.DrawTileGridSystem`2<ProjectM.ShowLineOfSightTiles,ProjectM.ShowLineOfSightTileSystem/GridIsActive>

	Interfaces:

	Nested Types:
		ProjectM.ShowLineOfSightTileSystem/GridIsActive
		ProjectM.ShowLineOfSightTileSystem/ShowLineOfSightTilesJob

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
		File Offset 0x01E20000
		Ram Offset 0x181e21200
		Virtual Method Slot: 14

	Method: OnUpdateDrawGridSystem:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E200F0
		Ram Offset 0x181e212f0
		Virtual Method Slot: 16

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E20390
		Ram Offset 0x181e21590
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01E200B0
		Ram Offset 0x181e212b0
		Virtual Method Slot: 4
