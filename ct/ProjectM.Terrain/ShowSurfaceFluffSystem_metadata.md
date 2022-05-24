Type: ProjectM.Terrain.ShowSurfaceFluffSystem:
	Base Class: 
		ProjectM.DrawTileGridSystem`2<ProjectM.Terrain.ShowSurfaceFluffDebug,ProjectM.Terrain.ShowSurfaceFluffSystem/GridIsActive>

	Interfaces:

	Nested Types:
		ProjectM.Terrain.ShowSurfaceFluffSystem/GridIsActive
		ProjectM.Terrain.ShowSurfaceFluffSystem/ShowSurfaceFluffJob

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
		File Offset 0x02A21D30
		Ram Offset 0x182a22f30
		Virtual Method Slot: 14

	Method: OnUpdateDrawGridSystem:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02A21EB0
		Ram Offset 0x182a230b0
		Virtual Method Slot: 16

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02A22150
		Ram Offset 0x182a23350
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02A21E70
		Ram Offset 0x182a23070
		Virtual Method Slot: 4
