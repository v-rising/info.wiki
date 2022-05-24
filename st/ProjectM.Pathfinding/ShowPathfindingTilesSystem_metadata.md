Type: ProjectM.ShowPathfindingTilesSystem:
	Base Class: 
		ProjectM.DrawTileGridSystem`2<ProjectM.ShowPathfindingTiles,ProjectM.ShowPathfindingTilesSystem/GridIsActive>

	Interfaces:

	Nested Types:
		ProjectM.ShowPathfindingTilesSystem/GridIsActive
		ProjectM.ShowPathfindingTilesSystem/ShowPathfindingTilesJob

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
		File Offset 0x03BBC140
		Ram Offset 0x183bbcd40
		Virtual Method Slot: 14

	Method: OnUpdateDrawGridSystem:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03BBC2C0
		Ram Offset 0x183bbcec0
		Virtual Method Slot: 16

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03BBC580
		Ram Offset 0x183bbd180
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x03BBC280
		Ram Offset 0x183bbce80
		Virtual Method Slot: 4
