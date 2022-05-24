Type: BlockCoordinate


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockCoordinate
	System.Void .ctor(System.UInt32 x, System.UInt32 y)
		this.X = x
		this.Y = y
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockCoordinate
	static System.Boolean op_Equality(ProjectM.Terrain.BlockCoordinate obj1, ProjectM.Terrain.BlockCoordinate obj2)

		if (obj1 != obj2)
		    ulong local2 = 0
		    return local2
		endif
        
		System.Boolean local3 = obj1 == obj2
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockCoordinate
	static System.Boolean op_Inequality(ProjectM.Terrain.BlockCoordinate obj1, ProjectM.Terrain.BlockCoordinate obj2)

		if (obj1 != obj2)
		    return True
		endif
        
		System.Boolean local2 = obj1 != obj2
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockCoordinate
	System.Boolean Equals(ProjectM.Terrain.BlockCoordinate other)

		if (constant1 != other)
		    ulong local2 = 0
		    return local2
		endif
        
		System.Boolean local3 = this.Y == other
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockCoordinate
	System.Boolean Equals(System.Object obj)

		if (obj != 0)

		    if (obj != 0)
		        local3 = obj

		        if (constant10 == local3)
		            System.Boolean local4 = this.Y == local3
		            return local4
		        endif
                
		        ulong local5 = 0
		        return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockCoordinate
	System.Int32 GetHashCode()

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockCoordinate
	System.Boolean IsValidCoordinate()

		System.Boolean isValidBlockCoordinate = ProjectM.Terrain.TerrainUtility.IsValidBlockCoordinate()
		return isValidBlockCoordinate



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockCoordinate
	System.Int32 GetIndex()
		System.UInt32 uInt32 = this.Y
		return uInt32



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockCoordinate
	static ProjectM.Terrain.TerrainCoordinate op_Implicit(ProjectM.Terrain.BlockCoordinate e)
		ulong local1 = 0
		e.X = local1
		e. = local1
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		return e


