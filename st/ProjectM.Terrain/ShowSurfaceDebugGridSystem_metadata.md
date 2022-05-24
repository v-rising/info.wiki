Type: ProjectM.Terrain.ShowSurfaceDebugGridSystem:
	Base Class: 
		ProjectM.DrawTileGridSystem`2<ProjectM.Terrain.ShowSurfaceTypeGrid,ProjectM.Terrain.ShowSurfaceDebugGridSystem/GridIsActive>

	Interfaces:

	Nested Types:
		ProjectM.Terrain.ShowSurfaceDebugGridSystem/GridIsActive
		ProjectM.Terrain.ShowSurfaceDebugGridSystem/ShowSurfaceTypesJob

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _TerrainSurfaceManager
		Type: ProjectM.Terrain.TerrainSurfaceManager
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _DrawGridQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA8
		Has Default: False

	Method: OnCreateDrawGridSystem:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0110FCD0
		Ram Offset 0x1811108d0
		Virtual Method Slot: 14

	Method: OnUpdateDrawGridSystem:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0110FE90
		Ram Offset 0x181110a90
		Virtual Method Slot: 16

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01110270
		Ram Offset 0x181110e70
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0110FE50
		Ram Offset 0x181110a50
		Virtual Method Slot: 4
