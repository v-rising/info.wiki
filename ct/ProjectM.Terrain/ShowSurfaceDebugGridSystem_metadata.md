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
		File Offset 0x02A21170
		Ram Offset 0x182a22370
		Virtual Method Slot: 14

	Method: OnUpdateDrawGridSystem:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02A21330
		Ram Offset 0x182a22530
		Virtual Method Slot: 16

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02A21710
		Ram Offset 0x182a22910
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02A212F0
		Ram Offset 0x182a224f0
		Virtual Method Slot: 4
