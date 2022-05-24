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
		File Offset 0x02A20BD0
		Ram Offset 0x182a21dd0
		Virtual Method Slot: 14

	Method: OnDestroyDrawGridSystem:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02A20D80
		Ram Offset 0x182a21f80
		Virtual Method Slot: 15

	Method: OnUpdateDrawGridSystem:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02A20E70
		Ram Offset 0x182a22070
		Virtual Method Slot: 16

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02A21120
		Ram Offset 0x182a22320
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02A20D40
		Ram Offset 0x182a21f40
		Virtual Method Slot: 4
