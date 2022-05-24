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
		File Offset 0x01110890
		Ram Offset 0x181111490
		Virtual Method Slot: 14

	Method: OnUpdateDrawGridSystem:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01110A10
		Ram Offset 0x181111610
		Virtual Method Slot: 16

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01110CB0
		Ram Offset 0x1811118b0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x011109D0
		Ram Offset 0x1811115d0
		Virtual Method Slot: 4
