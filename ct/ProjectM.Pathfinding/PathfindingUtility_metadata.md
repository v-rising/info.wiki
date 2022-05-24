Type: ProjectM.Pathfinding.PathfindingUtility:
	Base Class: 
		System.Object

	Interfaces:

	Method: WorldToPathfinding:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x052CFB30
		Ram Offset 0x1852d0d30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: worldSpaceRadius
			Type: System.Single
			Default Value: 
	Method: WorldToPathfinding:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x052CFB70
		Ram Offset 0x1852d0d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: y
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: worldSpaceRadius
			Type: System.Single
			Default Value: 
	Method: PathfindingToWorld:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x052CF320
		Ram Offset 0x1852d0520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: worldSpaceRadius
			Type: System.Single
			Default Value: 
	Method: PathfindingToWorld:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x052CF360
		Ram Offset 0x1852d0560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: y
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: worldSpaceRadius
			Type: System.Single
			Default Value: 
	Method: WorldToPathfindingTile:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x052CFAF0
		Ram Offset 0x1852d0cf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: worldSpaceRadius
			Type: System.Single
			Default Value: 
	Method: TryFindValidTile:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x052CF950
		Ram Offset 0x1852d0b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: worldSpaceRadius
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: agentTerrainData
			Type: ProjectM.Pathfinding.TerrainData
			Default Value: 
		Parameter 3:
			Name: terrainChunks
			Type: ProjectM.Terrain.TerrainChunkLookup
			Default Value: 
		Parameter 4:
			Name: pathfindingTerrainDataBuffers
			Type: ProjectM.Pathfinding.PathfindingTerrainDataBuffersReadOnly
			Default Value: 
		Parameter 5:
			Name: result
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: WorldToPathfindingTile:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x052CFAC0
		Ram Offset 0x1852d0cc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: y
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: worldSpaceRadius
			Type: System.Single
			Default Value: 
	Method: PathfindingTileToWorld:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x052CF270
		Ram Offset 0x1852d0470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tile
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 1:
			Name: worldSpaceRadius
			Type: System.Single
			Default Value: 
	Method: PathfindingTileToWorld:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x052CF2C0
		Ram Offset 0x1852d04c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: y
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: worldSpaceRadius
			Type: System.Single
			Default Value: 
	Method: SetImpassableWithinBounds:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x052CF390
		Ram Offset 0x1852d0590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: terrainData
			Type: Unity.Collections.NativeArray`1<ProjectM.Pathfinding.TerrainData>
			Default Value: 
		Parameter 1:
			Name: arraySize
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 2:
			Name: bounds
			Type: ProjectM.BoundsMinMax
			Default Value: 
		Parameter 3:
			Name: impassableCount
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: addInsteadOfSet
			Type: System.Boolean
			Default Value: 
	Method: GetAgentSize:
		Accessibility: Public
		Return Type: ProjectM.Pathfinding.PathfindingAgentSize
		File Offset 0x052CEE90
		Ram Offset 0x1852d0090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mapCollisionRadius
			Type: System.Single
			Default Value: 
	Method: LineOfSight:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x052CEF30
		Ram Offset 0x1852d0130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: startWorldPos
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: endWorldPos
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: mapCollisionRadius
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: agentTerraninData
			Type: ProjectM.Pathfinding.TerrainData
			Default Value: 
		Parameter 4:
			Name: terrainChunks
			Type: ProjectM.Terrain.TerrainChunkLookup
			Default Value: 
		Parameter 5:
			Name: pathfindingTerrainDataBuffers
			Type: ProjectM.Pathfinding.PathfindingTerrainDataBuffersReadOnly
			Default Value: 
	Method: TryFindFirstWalkable:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x052CF570
		Ram Offset 0x1852d0770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: startWorldPos
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: endWorldPos
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 2:
			Name: mapCollisionRadius
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: agentTerrainData
			Type: ProjectM.Pathfinding.TerrainData
			Default Value: 
		Parameter 4:
			Name: terrainChunks
			Type: ProjectM.Terrain.TerrainChunkLookup
			Default Value: 
		Parameter 5:
			Name: pathfindingTerrainDataBuffers
			Type: ProjectM.Pathfinding.PathfindingTerrainDataBuffersReadOnly
			Default Value: 
		Parameter 6:
			Name: result
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: CopyPath:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x052CEB00
		Ram Offset 0x1852cfd00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: from
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: to
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: aiDebugEnabled
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: getPathRequest
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Pathfinding.PathRequest>
			Default Value: 
		Parameter 4:
			Name: getLastPathRequest
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Pathfinding.LastPathRequest>
			Default Value: 
		Parameter 5:
			Name: getPathBuffer
			Type: Unity.Entities.BufferFromEntity`1<ProjectM.Pathfinding.PathBuffer>
			Default Value: 
		Parameter 6:
			Name: getUnsmoothedPathBuffer
			Type: Unity.Entities.BufferFromEntity`1<ProjectM.Pathfinding.UnsmoothedPathBuffer>
			Default Value: 
		Parameter 7:
			Name: getPathRequestFilledSegments
			Type: Unity.Entities.BufferFromEntity`1<ProjectM.Pathfinding.PathRequestFilledSegmentBuffer>
			Default Value: 
		Parameter 8:
			Name: getPathRequestSolveDebug
			Type: Unity.Entities.BufferFromEntity`1<ProjectM.Pathfinding.PathRequestSolveDebugBuffer>
			Default Value: 