Type: ChunkEdgeUtilities


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkEdgeUtilities
	static ProjectM.Terrain.ChunkEdge RotateChunkEdgeToWorldSpace(ProjectM.Terrain.OrthogonalRotation chunkRotation, ProjectM.Terrain.ChunkEdge chunkSpaceEdge)
		 += chunkRotation
		System.UInt64 local3 = (System.UInt64) chunkRotation / 90
		local3 += local3

		if (local3 > 0)

		    if (chunkSpaceEdge != constant3)

		        if (chunkSpaceEdge != constant3)

		            if (chunkSpaceEdge != constant3)

		                if (chunkSpaceEdge != constant3)
                            goto INSN_1827BD91A
                        endif
		            else
		            else
		            else
		            endif
                    

		            if (chunkSpaceEdge == constant3)
		            endif
                    
		            return chunkSpaceEdge



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkEdgeUtilities
	static ProjectM.Terrain.ChunkEdge RotateWorldEdgeToChunkSpace(ProjectM.Terrain.OrthogonalRotation chunkRotation, ProjectM.Terrain.ChunkEdge worldSpaceEdge)
		 += chunkRotation
		System.UInt64 local3 = (System.UInt64) chunkRotation / 90
		local3 += local3

		if (local3 > 0)

		    if (worldSpaceEdge != constant3)

		        if (worldSpaceEdge != constant3)

		            if (worldSpaceEdge != constant3)

		                if (worldSpaceEdge != constant3)
                            goto INSN_1827BD97A
                        endif
		            else
		            else
		            else
		            endif
                    

		            if (worldSpaceEdge == constant3)
		            endif
                    
		            return worldSpaceEdge


