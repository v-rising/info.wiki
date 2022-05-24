Type: ProjectM.Terrain.ShowSurfaceEnabledGridSystem:
	Base Class: 
		ProjectM.DrawTileGridSystem`2<ProjectM.Terrain.ShowSurfaceEnabledGrid,ProjectM.Terrain.ShowSurfaceEnabledGridSystem/GridIsActive>

	Interfaces:

	Nested Types:
		ProjectM.Terrain.ShowSurfaceEnabledGridSystem/GridIsActive
		ProjectM.Terrain.ShowSurfaceEnabledGridSystem/ShowSurfaceTypesJob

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
		File Offset 0x011102B0
		Ram Offset 0x181110eb0
		Virtual Method Slot: 14

	Method: OnUpdateDrawGridSystem:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01110470
		Ram Offset 0x181111070
		Virtual Method Slot: 16

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01110850
		Ram Offset 0x181111450
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01110430
		Ram Offset 0x181111030
		Virtual Method Slot: 4
