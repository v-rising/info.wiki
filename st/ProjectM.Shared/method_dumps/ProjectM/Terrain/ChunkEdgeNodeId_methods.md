Type: ChunkEdgeNodeId


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkEdgeNodeId
	System.Boolean Equals(ProjectM.Terrain.ChunkEdgeNodeId other)

		if (constant1 != other)
		    ulong local2 = 0
		    return local2
		endif
        
		System.Boolean local3 = this.NodeInEdge == other
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkEdgeNodeId
	System.Boolean Equals(System.Object obj)

		System.Boolean boolean = Equality.StandardEquals<ProjectM.Terrain.ChunkEdgeNodeId>()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkEdgeNodeId
	System.Int32 GetHashCode()
		System.Byte nodeInEdge = this.NodeInEdge
		 += 527
		System.Int64 local2 = constant1 * 31
		local2 += nodeInEdge
		return local2


