Type: ProjectM.Pathfinding.PathfindingTerrain:
	Base Class: 
		System.ValueType

	Interfaces:

	Static Field: SegmentSize
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 40

	Static Field: SegmentsPerChunk
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 8

	Field: AgentSize
		Type: ProjectM.Pathfinding.PathfindingAgentSize
		Offset in Defining Type: 0x0
		Has Default: False

	Field: RawTerrainAccessor
		Type: ProjectM.Pathfinding.PathfindingTerrainDataBuffersReadOnly
		Offset in Defining Type: 0x8
		Has Default: False

	Field: TerrainChunks
		Type: ProjectM.Terrain.TerrainChunkLookup
		Offset in Defining Type: 0x58
		Has Default: False

	Field: StartSegment
		Type: Unity.Mathematics.int2
		Offset in Defining Type: 0x68
		Has Default: False

	Field: SegmentCount
		Type: Unity.Mathematics.int2
		Offset in Defining Type: 0x70
		Has Default: False

	Field: Terrain
		Type: Unity.Collections.NativeArray`1<ProjectM.Pathfinding.TerrainData>
		Offset in Defining Type: 0x78
		Has Default: False

	Field: SolverDebugData
		Type: Unity.Collections.NativeArray`1<ProjectM.Pathfinding.PathRequestSolveDebugBuffer>
		Offset in Defining Type: 0x88
		Has Default: False

	Field: FilledSegments
		Type: Unity.Collections.NativeArray`1<System.Boolean>
		Offset in Defining Type: 0x98
		Has Default: False

	Method: TerrainIndexForWorldTile:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x052CEAA0
		Ram Offset 0x1852cfca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldTile
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: SegmentOutOfBounds:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x052CE8E0
		Ram Offset 0x1852cfae0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localSegment
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: SegmentExists:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x052CE8A0
		Ram Offset 0x1852cfaa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localSegment
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: SegmentIndexFromSegment:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x052CE8D0
		Ram Offset 0x1852cfad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localSegment
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: LocalSegmentFromWorldTile:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x052CE5C0
		Ram Offset 0x1852cf7c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldTile
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: FillSegment:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x052CE2C0
		Ram Offset 0x1852cf4c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localSegment
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: Debug:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x052CE280
		Ram Offset 0x1852cf480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: g
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: h
			Type: System.Single
			Default Value: 
	Method: SetupSearchArea:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x052CE950
		Ram Offset 0x1852cfb50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: searchBounds
			Type: ProjectM.BoundsMinMax
			Default Value: 
		Parameter 1:
			Name: pathRequestFilledSegmentElements
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Pathfinding.PathRequestFilledSegmentBuffer>
			Default Value: 
		Parameter 2:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
		Parameter 3:
			Name: terrainData
			Type: Unity.Collections.NativeArray`1<ProjectM.Pathfinding.TerrainData>
			Default Value: 
	Method: SegmentDataForBounds:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x052CE630
		Ram Offset 0x1852cf830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: searchBounds
			Type: ProjectM.BoundsMinMax
			Default Value: 
		Parameter 1:
			Name: startSegment
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 2:
			Name: segmentCount
			Type: Unity.Mathematics.int2
			Default Value: 