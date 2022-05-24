Type: TerrainData


	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.TerrainData
	System.Void Set(ProjectM.Pathfinding.TerrainType terrainType, System.Byte value)
		terrainType.value__ = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.TerrainData
	System.Byte Get(ProjectM.Pathfinding.TerrainType terrainType)
		return terrainType



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.TerrainData
	System.Boolean Equals(ProjectM.Pathfinding.TerrainData other)
		System.Byte byte = other._B1
		System.Byte byte2 = this._B2
		System.Byte byte3 = this._B4
		System.Boolean local5 = this._B1 == byte
		System.Boolean local6 = constant2 == constant1
		System.Byte byte4 = other._B3
		System.Boolean local9 = this._B3 == byte4
		local9 = local5
		return local9



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.TerrainData
	System.Void Increment(ProjectM.Pathfinding.TerrainType terrainType)
		terrainType += this
		System.Int64 local2 = 255
		 += 1
		terrainType.value__ = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.TerrainData
	System.Void Increase(ProjectM.Pathfinding.TerrainType terrainType, System.Byte amount)
		terrainType += amount
		System.Int64 local3 = 255
		if (terrainType < local3) System.Byte local4 = terrainType.value__
		terrainType.value__ = local4
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.TerrainData
	System.Void Decrease(ProjectM.Pathfinding.TerrainType terrainType, System.Byte amount)
		terrainType += this
		 -= amount
		ulong local3 = 0
		terrainType.value__ = local3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.TerrainData
	static System.Single Reduce(ProjectM.Pathfinding.TerrainData agent, ProjectM.Pathfinding.TerrainData tile)
		ulong local2 = 0
		tile -= agent

		if (constant1 == 255)

		    if ( == 0)
		    endif
            
		    agent += 1
		    local2 += agent
		    local2 += constant1
		    agent -= agent

		    if (local2 != 0)
		        return 
		    endif
            
		    return constant7



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.TerrainData
	static ProjectM.Pathfinding.TerrainData op_Addition(ProjectM.Pathfinding.TerrainData a, ProjectM.Pathfinding.TerrainData b)
		a.TerrainTypes = constant2
		System.Byte byte = b._B4
		a._B4 = byte
		return a


