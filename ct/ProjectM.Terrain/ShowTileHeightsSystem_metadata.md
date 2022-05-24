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
		File Offset 0x02A22190
		Ram Offset 0x182a23390
		Virtual Method Slot: 14

	Method: OnUpdateDrawGridSystem:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02A222F0
		Ram Offset 0x182a234f0
		Virtual Method Slot: 16

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02A22650
		Ram Offset 0x182a23850
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02A222B0
		Ram Offset 0x182a234b0
		Virtual Method Slot: 4
