Type: TileUpdateJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingTileUpdateSystem_WriteOtherSizes/TileUpdateJob
	System.Void Execute()
		ulong local1 = 0

		System.Int32 length = this.Length

		if (length > 0)

		    T item = .Item

		    this.HandleDirtyEvent()
		    local1 += 1

		    System.Int32 length2 = this.Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingTileUpdateSystem_WriteOtherSizes/TileUpdateJob
	System.Void HandleDirtyEvent(ProjectM.BoundsMinMax worldBounds)
		ulong local3 = 0
		System.Int32 3 = 3

		worldBounds.LogIfUnreasonable(3, local3) //(BoundsCheckSource source, Int32 guidHash)

		this.UpdateDirtyBoundsBasedOnHalfSize()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingTileUpdateSystem_WriteOtherSizes/TileUpdateJob
	System.Void UpdateDirtyBoundsBasedOnHalfSize(ProjectM.BoundsMinMax worldBounds, ProjectM.Pathfinding.PathfindingAgentSize agentSize, ProjectM.Pathfinding.PathfindingAgentSize halfAgentSize)
		ulong local5 = 0
		local7 -= agentSize
		local7 -= agentSize
		local7 += agentSize

		[instruction error - managed method being called is null]
		System.Int32 5 = 5
		ulong local10 = 0

		local7.LogIfUnreasonable(5, local10) //(BoundsCheckSource source, Int32 guidHash)
		System.Int32 2 = 2

		Unity.Collections.NativeArray`1<ProjectM.Terrain.TerrainChunk/Intersection> intersectingChunks = ProjectM.Terrain.TerrainChunk.GetIntersectingChunks()

		if (intersectingChunks > 0)

		    System.Boolean boolean = .TryGetCoreChunk()

		    if (boolean != False)

		        ProjectM.BoundsMinMax chunkBounds = .GetChunkBounds()

		        Unity.Collections.NativeArray`1<ProjectM.Pathfinding.TerrainData> bufferFromEntity = .GetBufferFromEntity()

		        Unity.Collections.NativeArray`1<ProjectM.Pathfinding.TerrainData> bufferFromEntity2 = .GetBufferFromEntity()

		        NativeArrayUtilities.CopyWithinBounds<ProjectM.Pathfinding.TerrainData>()
		    endif
            
		    local5 += 1
		    local5 += 24
		endif
        

		this.IncrementFromNeighbour()

		this.IncrementFromNeighbour()

		this.IncrementFromNeighbour()
		throw new System.MissingMethodException()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingTileUpdateSystem_WriteOtherSizes/TileUpdateJob
	System.Void IncrementFromNeighbour(Unity.Collections.NativeArray`1<ProjectM.Terrain.TerrainChunk/Intersection> dirtySegments, ProjectM.Pathfinding.PathfindingAgentSize agentSize, ProjectM.Pathfinding.PathfindingAgentSize halfAgentSize, Unity.Mathematics.int2 srcOffset)
		System.Int32 m_Length = dirtySegments.m_Length
		ulong local6 = 0

		if (m_Length > 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE

		    System.Boolean boolean = .TryGetCoreChunk()

		    if (boolean != False)

		        Unity.Collections.NativeArray`1<ProjectM.Pathfinding.TerrainData> bufferFromEntity = .GetBufferFromEntity()

		        ProjectM.BoundsMinMax boundsMinMax = .Offset()
		        ulong local15 = 0
		        System.Int32 4 = 4

		        .LogIfUnreasonable(4, local15) //(BoundsCheckSource source, Int32 guidHash)
		        System.Int32 2 = 2

		        Unity.Collections.NativeArray`1<ProjectM.Terrain.TerrainChunk/Intersection> intersectingChunks = ProjectM.Terrain.TerrainChunk.GetIntersectingChunks()
		        ulong local18 = 0

		        if (intersectingChunks > 0)
		            ulong local19 = 0
		            ulong local20 = 0

		            ProjectM.BoundsMinMax chunkBounds = local19.GetChunkBounds()
		            local23 -= 
		            local23 -= constant6
		            System.UInt64 local26 = (System.UInt64) m_Length / 320
		            local26 += local26
		            m_Length -= local26
		            System.UInt64 local28 = (System.UInt64) m_Length / 320
		            local28 += local28
		            ulong local29 = 0
		            m_Length -= local28

		            Unity.Mathematics.int2 size = m_Length.GetSize()

		            System.Boolean boolean2 = m_Length.TryGetCoreChunk(local29, local20) //(TerrainChunk coordinate, Entity& terrainChunkEntity)

		            if (boolean2 != False)
		                ulong local33 = 0

		                Unity.Collections.NativeArray`1<ProjectM.Pathfinding.TerrainData> bufferFromEntity2 = local33.GetBufferFromEntity()

		                if (size >= m_Length)
                            goto INSN_18202C4A5
                        endif

		                if (size < m_Length)

		                    [instruction error - managed method being called is null]

		                    [instruction error - managed method being called is null]
		                    local18 += m_Length
		                      = local18.

		                    ProjectM.Pathfinding.TerrainData terrainData = ProjectM.Pathfinding.TerrainData.op_Addition()
		                    m_Length += 1
		                    size += 1
		                    System.Byte byte = terrainData._B4
		                    local18.m_value = constant25
		                    local18. = byte
		                endif
                        
		                local23 += 1
		                local23 += 1
		            else
		                m_Length += size

		                [instruction error - managed method being called is null]
		                System.Byte local44 = halfAgentSize.value__
		                System.Byte local46 = local44 * halfAgentSize

		                ProjectM.Pathfinding.PathfindingUtility.SetImpassableWithinBounds()
		            endif
                    
		            local18 += 1
		             += 24
		        endif
                
		        throw new System.MissingMethodException()
		    endif
            
		     += 24
		endif
        
		return


