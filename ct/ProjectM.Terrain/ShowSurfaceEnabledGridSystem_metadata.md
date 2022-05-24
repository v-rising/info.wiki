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
		File Offset 0x02A21750
		Ram Offset 0x182a22950
		Virtual Method Slot: 14

	Method: OnUpdateDrawGridSystem:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02A21910
		Ram Offset 0x182a22b10
		Virtual Method Slot: 16

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02A21CF0
		Ram Offset 0x182a22ef0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02A218D0
		Ram Offset 0x182a22ad0
		Virtual Method Slot: 4
