Type: ProjectM.Terrain.ShowControlledAreaIdGridSystem:
	Base Class: 
		ProjectM.DrawTileGridSystem`2<ProjectM.Terrain.ShowControllableAreaGrid,ProjectM.Terrain.ShowControlledAreaIdGridSystem/GridIsActive>

	Interfaces:

	Nested Types:
		ProjectM.Terrain.ShowControlledAreaIdGridSystem/GridIsActive
		ProjectM.Terrain.ShowControlledAreaIdGridSystem/ShowAreaTypesJob

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _DrawGridQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _EditorTerrainInstanceAccessor
		Type: SingletonAccessor`1<ProjectM.Terrain.TerrainPrefabInstance>
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: _CachedChunkRoadGraph
		Type: ProjectM.Terrain.ChunkRoadGraph
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: _CachedRoadTypes
		Type: Unity.Collections.NativeHashMap`2<System.Byte,ProjectM.Terrain.RoadTypeSettings>
		Offset in Defining Type: 0xC8
		Has Default: False

	Method: OnCreateDrawGridSystem:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0110F730
		Ram Offset 0x181110330
		Virtual Method Slot: 14

	Method: OnDestroyDrawGridSystem:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0110F8E0
		Ram Offset 0x1811104e0
		Virtual Method Slot: 15

	Method: OnUpdateDrawGridSystem:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0110F9D0
		Ram Offset 0x1811105d0
		Virtual Method Slot: 16

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0110FC80
		Ram Offset 0x181110880
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0110F8A0
		Ram Offset 0x1811104a0
		Virtual Method Slot: 4
