Type: ProjectM.ShowTilePlacementSystem:
	Base Class: 
		ProjectM.DrawTileGridSystem`2<ProjectM.ShowTilePlacement,ProjectM.ShowTilePlacementSystem/GridIsActive>

	Interfaces:

	Nested Types:
		ProjectM.ShowTilePlacementSystem/GridIsActive
		ProjectM.ShowTilePlacementSystem/HoverData
		ProjectM.ShowTilePlacementSystem/ShowTilePlacementJob

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _DrawQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _TileModelSpatialLookupMap
		Type: ProjectM.Tiles.TileModelSpatialLookupMap
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0xB8
		Has Default: False

	Method: OnCreateDrawGridSystem:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047DD660
		Ram Offset 0x1847de260
		Virtual Method Slot: 14

	Method: OnUpdateDrawGridSystem:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047DD860
		Ram Offset 0x1847de460
		Virtual Method Slot: 16

	Method: GetText:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x047DD380
		Ram Offset 0x1847ddf80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabCollectionSystem
			Type: ProjectM.PrefabCollectionSystem
			Default Value: 
		Parameter 1:
			Name: hoverDatas
			Type: Unity.Collections.NativeQueue`1<ProjectM.ShowTilePlacementSystem/HoverData>
			Default Value: 
	Method: SetChunkPlacementColor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x047DE160
		Ram Offset 0x1847ded60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileModelPosition
			Type: ProjectM.TilePosition
			Default Value: 
		Parameter 1:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: placementTiles
			Type: ProjectM.Tiles.TileDatas2dArray`1<ProjectM.PlacementData>
			Default Value: 
		Parameter 3:
			Name: tileModelWorldBounds
			Type: ProjectM.BoundsMinMax
			Default Value: 
		Parameter 4:
			Name: mouseTile
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 5:
			Name: hoveredPlacementDatas
			Type: Unity.Collections.NativeQueue`1/ParallelWriter<ProjectM.ShowTilePlacementSystem/HoverData>
			Default Value: 
		Parameter 6:
			Name: instanceData
			Type: ProjectM.DrawTileGridJob`1/Instance<ProjectM.ShowTilePlacement>
			Default Value: 
		Parameter 7:
			Name: intersection
			Type: ProjectM.DrawTileGridJob`1/TerrainChunkIntersection<ProjectM.ShowTilePlacement>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047DE4E0
		Ram Offset 0x1847df0e0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x047DD820
		Ram Offset 0x1847de420
		Virtual Method Slot: 4
