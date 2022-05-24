Type: ProjectM.Pathfinding.PathfindingUtility:
	Base Class: 
		System.Object

	Interfaces:

	Method: WorldToPathfinding:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x03BBA260
		Ram Offset 0x183bbae60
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
		File Offset 0x03BBA2A0
		Ram Offset 0x183bbaea0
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
		File Offset 0x03BB9A50
		Ram Offset 0x183bba650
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
		File Offset 0x03BB9A90
		Ram Offset 0x183bba690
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
		File Offset 0x03BBA220
		Ram Offset 0x183bbae20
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
		File Offset 0x03BBA080
		Ram Offset 0x183bbac80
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
		File Offset 0x03BBA1F0
		Ram Offset 0x183bbadf0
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
		File Offset 0x03BB99A0
		Ram Offset 0x183bba5a0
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
		File Offset 0x03BB99F0
		Ram Offset 0x183bba5f0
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
		File Offset 0x03BB9AC0
		Ram Offset 0x183bba6c0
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
		File Offset 0x03BB95C0
		Ram Offset 0x183bba1c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mapCollisionRadius
			Type: System.Single
			Default Value: 
	Method: LineOfSight:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03BB9660
		Ram Offset 0x183bba260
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
		File Offset 0x03BB9CA0
		Ram Offset 0x183bba8a0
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
		File Offset 0x03BB9230
		Ram Offset 0x183bb9e30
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