Type: ChunkEdgeTemplateUtilities


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkEdgeTemplateUtilities
	static System.Void GetEdgeData(ProjectM.Terrain.TerrainTileMapData chunkAsset, ProjectM.Terrain.ChunkEdge chunkSpaceEdge, ProjectM.Terrain.ChunkEdgeDirection& edgeDirection, ProjectM.Terrain.ChunkEdgeTemplate& edgeTemplate, System.Boolean& edgeLocked, System.Collections.Generic.List`1<ProjectM.Terrain.ChunkEdgePathNode>& customEdgePathNodes)

		if (chunkSpaceEdge != constant1)

		    if (chunkSpaceEdge != constant1)

		        if (chunkSpaceEdge != constant1)

		            if (chunkSpaceEdge == constant2)
		                ProjectM.Terrain.ChunkEdgeDirection rightEdgeDirection = chunkAsset.RightEdgeDirection
		                edgeDirection.value__ = rightEdgeDirection
		                ProjectM.Terrain.ChunkEdgeTemplate rightEdge = chunkAsset.RightEdge
		                edgeTemplate. = rightEdge
		            endif
                    
		            ProjectM.Terrain.ChunkEdgeDirection leftEdgeDirection = chunkAsset.LeftEdgeDirection
		            edgeDirection.value__ = leftEdgeDirection
		            ProjectM.Terrain.ChunkEdgeTemplate leftEdge = chunkAsset.LeftEdge
		            edgeTemplate. = leftEdge
		        endif
                
		        ProjectM.Terrain.ChunkEdgeDirection bottomEdgeDirection = chunkAsset.BottomEdgeDirection
		        edgeDirection.value__ = bottomEdgeDirection
		        ProjectM.Terrain.ChunkEdgeTemplate bottomEdge = chunkAsset.BottomEdge
		        edgeTemplate. = bottomEdge
		    endif
            
		    ProjectM.Terrain.ChunkEdgeDirection topEdgeDirection = chunkAsset.TopEdgeDirection
		    edgeDirection.value__ = topEdgeDirection
		    ProjectM.Terrain.ChunkEdgeTemplate topEdge = chunkAsset.TopEdge
		    edgeTemplate. = topEdge
		    throw new System.NullReferenceException()
		endif
        
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkEdgeTemplateUtilities
	static System.Void SetEdgeData(ProjectM.Terrain.ChunkEdge chunkSpaceEdge, ProjectM.Terrain.TerrainTileMapData chunkData, ProjectM.Terrain.ChunkEdgeTemplate edgeTemplate, ProjectM.Terrain.ChunkEdgeDirection direction, System.Boolean locked)

		if (chunkSpaceEdge != constant1)

		    if (chunkSpaceEdge != constant1)

		        if (chunkSpaceEdge != constant1)

		            if (chunkSpaceEdge == constant2)
		                chunkData.RightEdge = edgeTemplate
		                chunkData.RightEdgeLocked = 0
		                chunkData.RightEdgeDirection = direction
		                return
		            endif
                    
		            chunkData.LeftEdge = edgeTemplate
		            chunkData.LeftEdgeLocked = 0
		            chunkData.LeftEdgeDirection = direction
		            return
		        endif
                
		        chunkData.BottomEdge = edgeTemplate
		        chunkData.BottomEdgeLocked = 0
		        chunkData.BottomEdgeDirection = direction
		        return
		    endif
            
		    chunkData.TopEdge = edgeTemplate
		    chunkData.TopEdgeLocked = 0
		    chunkData.TopEdgeDirection = direction
		    return
		    throw new System.NullReferenceException()
		endif
        
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkEdgeTemplateUtilities
	System.Void .ctor()

		base..ctor()
		return


