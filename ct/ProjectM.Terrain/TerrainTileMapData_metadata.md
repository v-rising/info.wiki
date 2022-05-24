Type: ProjectM.Terrain.TerrainTileMapData:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:

	Nested Types:
		ProjectM.Terrain.TerrainTileMapData/ReadyStateEnum
		ProjectM.Terrain.TerrainTileMapData/ApprovalState

	Static Field: ArtStatesRequiredForApproval
		Type: ProjectM.Terrain.TerrainTileMapData/ReadyStateEnum[]
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: GameplayStatesRequiredForApproval
		Type: ProjectM.Terrain.TerrainTileMapData/ReadyStateEnum[]
		Offset in Defining Type: 0x8
		Has Default: False

	Field: HasSpawnPoints
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: SerializedVersion
		Type: System.Int32
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: BlockSetReference
		Type: ProjectM.WeakAssetReference`1<ProjectM.Terrain.BlockSetData>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: SurfacePalette
		Type: SurfacePalette
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Mood
		Type: ProjectM.MoodSetting
		Offset in Defining Type: 0x30
		Has Default: False

	Field: TopologyMaterialOverrides
		Type: ProjectM.Terrain.ChunkTopologyMaterialOverrides
		Offset in Defining Type: 0x38
		Has Default: False

	Field: SceneGUID
		Type: System.String
		Offset in Defining Type: 0x40
		Has Default: False

	Field: Version
		Type: System.Int32
		Offset in Defining Type: 0x48
		Has Default: False

	Field: CornerTypes
		Type: System.UInt16[]
		Offset in Defining Type: 0x50
		Has Default: False

	Field: BlockVariants
		Type: System.Int32[]
		Offset in Defining Type: 0x58
		Has Default: False

	Field: BlocksHidden
		Type: System.Boolean[]
		Offset in Defining Type: 0x60
		Has Default: False

	Field: SurfaceControlColors
		Type: System.Int32[]
		Offset in Defining Type: 0x68
		Has Default: False

	Field: SurfaceControlIndexes
		Type: System.Int32[]
		Offset in Defining Type: 0x70
		Has Default: False

	Field: SurfaceBrushTypes
		Type: System.Byte[]
		Offset in Defining Type: 0x78
		Has Default: False

	Field: ControlledAreaTypes
		Type: System.Byte[]
		Offset in Defining Type: 0x80
		Has Default: False

	Field: ControlledAreaDatas
		Type: ProjectM.Terrain.ControlledAreaData[]
		Offset in Defining Type: 0x88
		Has Default: False

	Field: PaintedTileTypes
		Type: System.Byte[]
		Offset in Defining Type: 0x90
		Has Default: False

	Field: CornerLocked
		Type: System.Boolean[]
		Offset in Defining Type: 0x98
		Has Default: False

	Field: SurfaceTileLocked
		Type: System.Boolean[]
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: SurfaceTileEnabled
		Type: System.Boolean[]
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: BrushToIndex
		Type: ProjectM.Terrain.ChunkSurfaceBrush[]
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: RemappedDropTables
		Type: System.Collections.Generic.List`1<ProjectM.Terrain.ChunkDropTableRemapping>
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: SharedRemappedDropTables
		Type: System.Collections.Generic.List`1<ProjectM.Terrain.SharedChunkDropTableRemapping>
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: RemappedRandomizedSpawnChains
		Type: System.Collections.Generic.List`1<ProjectM.Terrain.ChunkRandomizedChainRemapping>
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: SharedRemappedRandomizedSpawnChains
		Type: System.Collections.Generic.List`1<ProjectM.Terrain.SharedChunkRandomizedChainRemapping>
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: SerializedRoadGraph
		Type: ProjectM.Terrain.SerializedChunkRoadGraph
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: ReadyState
		Type: ProjectM.Terrain.TerrainTileMapData/ReadyStateEnum
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: SceneType
		Type: ProjectM.Terrain.ChunkSceneType
		Offset in Defining Type: 0xE4
		Has Default: False

	Field: LeftEdgeLocked
		Type: System.Boolean
		Offset in Defining Type: 0xE5
		Has Default: False

	Field: RightEdgeLocked
		Type: System.Boolean
		Offset in Defining Type: 0xE6
		Has Default: False

	Field: TopEdgeLocked
		Type: System.Boolean
		Offset in Defining Type: 0xE7
		Has Default: False

	Field: BottomEdgeLocked
		Type: System.Boolean
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: LeftEdge
		Type: ProjectM.Terrain.ChunkEdgeTemplate
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: RightEdge
		Type: ProjectM.Terrain.ChunkEdgeTemplate
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: TopEdge
		Type: ProjectM.Terrain.ChunkEdgeTemplate
		Offset in Defining Type: 0x100
		Has Default: False

	Field: BottomEdge
		Type: ProjectM.Terrain.ChunkEdgeTemplate
		Offset in Defining Type: 0x108
		Has Default: False

	Field: LeftEdgePathNodes
		Type: System.Collections.Generic.List`1<ProjectM.Terrain.ChunkEdgePathNode>
		Offset in Defining Type: 0x110
		Has Default: False

	Field: RightEdgePathNodes
		Type: System.Collections.Generic.List`1<ProjectM.Terrain.ChunkEdgePathNode>
		Offset in Defining Type: 0x118
		Has Default: False

	Field: TopEdgePathNodes
		Type: System.Collections.Generic.List`1<ProjectM.Terrain.ChunkEdgePathNode>
		Offset in Defining Type: 0x120
		Has Default: False

	Field: BottomEdgePathNodes
		Type: System.Collections.Generic.List`1<ProjectM.Terrain.ChunkEdgePathNode>
		Offset in Defining Type: 0x128
		Has Default: False

	Field: LeftEdgeDirection
		Type: ProjectM.Terrain.ChunkEdgeDirection
		Offset in Defining Type: 0x130
		Has Default: False

	Field: RightEdgeDirection
		Type: ProjectM.Terrain.ChunkEdgeDirection
		Offset in Defining Type: 0x131
		Has Default: False

	Field: TopEdgeDirection
		Type: ProjectM.Terrain.ChunkEdgeDirection
		Offset in Defining Type: 0x132
		Has Default: False

	Field: BottomEdgeDirection
		Type: ProjectM.Terrain.ChunkEdgeDirection
		Offset in Defining Type: 0x133
		Has Default: False

	Field: _ChunkName
		Type: System.String
		Offset in Defining Type: 0x138
		Has Default: False

	Method: get_ChunkName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02A2DB30
		Ram Offset 0x182a2ed30
		Virtual Method Slot: 65535

	Method: set_ChunkName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02551430
		Ram Offset 0x182552630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: GetGameplayApprovalState:
		Accessibility: Public
		Return Type: ProjectM.Terrain.TerrainTileMapData/ApprovalState
		File Offset 0x02A2D4B0
		Ram Offset 0x182a2e6b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: readyState
			Type: ProjectM.Terrain.TerrainTileMapData/ReadyStateEnum
			Default Value: 
	Method: GetArtApprovalState:
		Accessibility: Public
		Return Type: ProjectM.Terrain.TerrainTileMapData/ApprovalState
		File Offset 0x02A2D310
		Ram Offset 0x182a2e510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: readyState
			Type: ProjectM.Terrain.TerrainTileMapData/ReadyStateEnum
			Default Value: 
	Method: GetOverallApprovalState:
		Accessibility: Public
		Return Type: ProjectM.Terrain.TerrainTileMapData/ApprovalState
		File Offset 0x02A2D650
		Ram Offset 0x182a2e850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: readyState
			Type: ProjectM.Terrain.TerrainTileMapData/ReadyStateEnum
			Default Value: 
	Method: CreateEditorRoadGraph:
		Accessibility: Public
		Return Type: ProjectM.Terrain.ChunkRoadGraph_Editor
		File Offset 0x02A2D300
		Ram Offset 0x182a2e500
		Virtual Method Slot: 65535

	Method: WriteRoadGraph:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02A2D9A0
		Ram Offset 0x182a2eba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pathGraph
			Type: ProjectM.Terrain.ChunkRoadGraph_Editor
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02A2DB20
		Ram Offset 0x182a2ed20
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A2DA40
		Ram Offset 0x182a2ec40
		Virtual Method Slot: 65535
