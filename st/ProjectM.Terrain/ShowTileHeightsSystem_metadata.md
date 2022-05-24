Type: ProjectM.Terrain.ShowTileHeightsSystem:
	Base Class: 
		ProjectM.DrawTileGridSystem`2<ProjectM.Terrain.ShowTileHeightsDebug,ProjectM.Terrain.ShowTileHeightsSystem/GridIsActive>

	Interfaces:

	Nested Types:
		ProjectM.Terrain.ShowTileHeightsSystem/GridIsActive
		ProjectM.Terrain.ShowTileHeightsSystem/ShowTileHeightsJob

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
		File Offset 0x01110CF0
		Ram Offset 0x1811118f0
		Virtual Method Slot: 14

	Method: OnUpdateDrawGridSystem:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01110E50
		Ram Offset 0x181111a50
		Virtual Method Slot: 16

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011111B0
		Ram Offset 0x181111db0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01110E10
		Ram Offset 0x181111a10
		Virtual Method Slot: 4
