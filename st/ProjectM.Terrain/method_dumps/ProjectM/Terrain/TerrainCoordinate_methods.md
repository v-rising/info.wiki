Type: TerrainCoordinate


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainCoordinate
	System.Void .ctor(ProjectM.Terrain.TerrainCoordinateSystem coordinateSystem, System.UInt32 x, System.UInt32 y)
		this.CoordinateSystem = coordinateSystem
		this.X = x
		this.Y = y
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainCoordinate
	static System.Boolean op_Equality(ProjectM.Terrain.TerrainCoordinate obj1, ProjectM.Terrain.TerrainCoordinate obj2)

		if (obj1.X == constant1)
		    System.UInt32 uInt32 = obj2.Y

		    if (obj1.Y == uInt32)
		        System.Boolean local3 = constant3 == constant2
		        return local3
		    endif
            
		    ulong local4 = 0
		    return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainCoordinate
	static System.Boolean op_Inequality(ProjectM.Terrain.TerrainCoordinate obj1, ProjectM.Terrain.TerrainCoordinate obj2)
		System.UInt32 uInt32 = obj1.Y

		if (constant1 == constant2)

		    if (uInt32 == obj2.Y)
		        System.Boolean local3 =  != constant3
		        return local3
		    endif
            
		    return True



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainCoordinate
	System.Boolean Equals(ProjectM.Terrain.TerrainCoordinate other)

		if (this.X == constant1)
		    System.UInt32 uInt32 = other.Y

		    if (this.Y == uInt32)
		        System.Boolean local3 = constant3 == constant2
		        return local3
		    endif
            
		    ulong local4 = 0
		    return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainCoordinate
	System.Boolean Equals(System.Object obj)

		if (obj != 0)

		    if (obj != 0)

		        if (this.X == constant10)
		            local3 = obj

		            if (this.Y == local3)
		                System.Boolean local4 = constant12 == constant11
		                return local4
		            endif
                    
		            ulong local5 = 0
		            return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainCoordinate
	System.Int32 GetHashCode()

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainCoordinate
	System.Boolean IsValidCoordinate()

		if (constant1 != 0)

		    if (constant1 != 0)

		        if (constant1 == 1)
		            System.UInt32 uInt32 = this.Y
		            System.UInt32 uInt322 = this.X

		            System.Boolean isValidCornerCoordinate = ProjectM.Terrain.TerrainUtility.IsValidCornerCoordinate(uInt322, uInt32) //(UInt32 x, UInt32 y)
		            return isValidCornerCoordinate
		        endif
                
		        System.UInt32 uInt323 = this.Y
		        System.UInt32 uInt324 = this.X

		        System.Boolean isValidBlockCoordinate = ProjectM.Terrain.TerrainUtility.IsValidBlockCoordinate(uInt324, uInt323) //(UInt32 x, UInt32 y)
		        return isValidBlockCoordinate
		    endif
            
		    System.UInt32 uInt325 = this.Y
		    System.UInt32 uInt326 = this.X

		    System.Boolean isValidTileCoordinate = ProjectM.Terrain.TerrainUtility.IsValidTileCoordinate(uInt326, uInt325) //(UInt32 x, UInt32 y)
		    return isValidTileCoordinate
		endif
        
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainCoordinate
	System.Int32 GetIndex()

		if (constant1 != 0)

		    if (constant1 != 0)

		        if (constant1 == 1)
		            System.Int64 local1 =  * 33
		            return local1
		        endif
                
		        System.UInt32 uInt32 = this.Y
		        return uInt32
		    endif
            
		    System.UInt32 uInt322 = this.Y
		    return uInt322
		endif
        
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor()


