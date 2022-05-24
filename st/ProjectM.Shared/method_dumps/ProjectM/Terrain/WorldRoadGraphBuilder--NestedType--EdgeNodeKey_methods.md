Type: EdgeNodeKey


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldRoadGraphBuilder/EdgeNodeKey
	System.Boolean Equals(ProjectM.Terrain.WorldRoadGraphBuilder/EdgeNodeKey other)
		ProjectM.Terrain.ChunkEdge edge = other.Edge

		[instruction error - managed method being called is null]

		if (edge != constant2)
		    ProjectM.Terrain.ChunkEdge edge2 = other.Edge

		    if (this.Edge == edge2)
		        System.Boolean local5 = this.EdgeNodeIndex == edge2
		        return local5
		    endif
            
		    ulong local6 = 0
		    return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldRoadGraphBuilder/EdgeNodeKey
	System.Boolean Equals(System.Object obj)
		ProjectM.Terrain.ChunkEdge edge = this.Edge

		System.Boolean boolean = Equality.StandardEquals<ProjectM.Terrain.WorldRoadGraphBuilder/EdgeNodeKey>()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldRoadGraphBuilder/EdgeNodeKey
	System.Int32 GetHashCode()

		[instruction error - managed method being called is null]
		System.Byte edgeNodeIndex = this.EdgeNodeIndex
		 += 527
		System.Int64 local3 =  * 31
		ProjectM.Terrain.ChunkEdge edge = this.Edge
		local3 += edge
		System.Int64 local5 = local3 * 31
		local5 += edgeNodeIndex
		return local5


