Type: BlockCornerCoordinate


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockCornerCoordinate
	System.Void .ctor(System.UInt32 x, System.UInt32 y)
		this.X = x
		this.Y = y
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockCornerCoordinate
	static System.Boolean op_Equality(ProjectM.Terrain.BlockCornerCoordinate obj1, ProjectM.Terrain.BlockCornerCoordinate obj2)

		if (obj1 != obj2)
		    ulong local2 = 0
		    return local2
		endif
        
		System.Boolean local3 = obj1 == obj2
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockCornerCoordinate
	static System.Boolean op_Inequality(ProjectM.Terrain.BlockCornerCoordinate obj1, ProjectM.Terrain.BlockCornerCoordinate obj2)

		if (obj1 != obj2)
		    return True
		endif
        
		System.Boolean local2 = obj1 != obj2
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockCornerCoordinate
	System.Boolean Equals(ProjectM.Terrain.BlockCornerCoordinate other)

		if (constant1 != other)
		    ulong local2 = 0
		    return local2
		endif
        
		System.Boolean local3 = this.Y == other
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockCornerCoordinate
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

	Declaring Type: ProjectM.Terrain.BlockCornerCoordinate
	System.Int32 GetHashCode()

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockCornerCoordinate
	System.Boolean IsValidCoordinate()

		System.Boolean isValidCornerCoordinate = ProjectM.Terrain.TerrainUtility.IsValidCornerCoordinate()
		return isValidCornerCoordinate



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockCornerCoordinate
	System.Int32 GetIndex()
		System.Int64 local1 =  * 33
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockCornerCoordinate
	static ProjectM.Terrain.TerrainCoordinate op_Implicit(ProjectM.Terrain.BlockCornerCoordinate e)
		ulong local1 = 0
		e.X = local1
		e. = local1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		return e


