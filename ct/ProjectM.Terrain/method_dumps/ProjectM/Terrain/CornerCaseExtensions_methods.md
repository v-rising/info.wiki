Type: CornerCaseExtensions


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CornerCaseExtensions
	static ProjectM.Terrain.CornerCaseType ToCornerCaseType(ProjectM.Terrain.CornerCase cornerCase)

		if (cornerCase <= 15)
		    System.Int32 local1 = cornerCase.value__
		    cornerCase += constant2
		    ulong local2 = 0
		    return local2
		    System.Int64 local3 = 1
		    return local3
		    System.Int64 local4 = 2
		    return local4
		    System.Int64 local5 = 3
		    return local5
		    System.Int64 local6 = 4
		    return local6
		endif
        
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CornerCaseExtensions
	static System.Boolean TryGetCornerValueArchetype(ProjectM.Terrain.CornerCase cornerCase, ProjectM.Terrain.BlockCorners& cornerValues)
		System.Int32 local2 = cornerCase.value__
		System.Int32 local3 = local2 - 1

		if (local3 <= 13)
		     += constant5
		    ProjectM.Terrain.BlockCorners archetype_BaseBlock = ProjectM.Terrain.BlockCorners.Archetype_BaseBlock
		    System.Int64 local5 = 1
		    cornerValues.C0 = archetype_BaseBlock
		    return local5
		    ProjectM.Terrain.BlockCorners archetype_DuoCase01_StraightWall = ProjectM.Terrain.BlockCorners.Archetype_DuoCase01_StraightWall
		    System.Int64 local7 = 1
		    return local7
		    ProjectM.Terrain.BlockCorners archetype_DuoCase02_Corner1 = ProjectM.Terrain.BlockCorners.Archetype_DuoCase02_Corner1
		    System.Int64 local9 = 1
		    return local9
		    ProjectM.Terrain.BlockCorners archetype_DuoCase03_Corner2 = ProjectM.Terrain.BlockCorners.Archetype_DuoCase03_Corner2
		    System.Int64 local11 = 1
		    return local11
		    ProjectM.Terrain.BlockCorners archetype_DuoCase04_DoubleCorner = ProjectM.Terrain.BlockCorners.Archetype_DuoCase04_DoubleCorner
		    System.Int64 local13 = 1
		    return local13
		    ProjectM.Terrain.BlockCorners archetype_TrioCase01 = ProjectM.Terrain.BlockCorners.Archetype_TrioCase01
		    System.Int64 local15 = 1
		    return local15
		    ProjectM.Terrain.BlockCorners archetype_TrioCase02 = ProjectM.Terrain.BlockCorners.Archetype_TrioCase02
		    System.Int64 local17 = 1
		    return local17
		    ProjectM.Terrain.BlockCorners archetype_TrioCase03 = ProjectM.Terrain.BlockCorners.Archetype_TrioCase03
		    System.Int64 local19 = 1
		    return local19
		    ProjectM.Terrain.BlockCorners archetype_TrioCase04 = ProjectM.Terrain.BlockCorners.Archetype_TrioCase04
		    System.Int64 local21 = 1
		    return local21
		    ProjectM.Terrain.BlockCorners archetype_TrioCase05 = ProjectM.Terrain.BlockCorners.Archetype_TrioCase05
		    System.Int64 local23 = 1
		    return local23
		    ProjectM.Terrain.BlockCorners archetype_TrioCase06 = ProjectM.Terrain.BlockCorners.Archetype_TrioCase06
		    System.Int64 local25 = 1
		    return local25
		    ProjectM.Terrain.BlockCorners archetype_TrioCase07 = ProjectM.Terrain.BlockCorners.Archetype_TrioCase07
		    System.Int64 local27 = 1
		    return local27
		    ProjectM.Terrain.BlockCorners archetype_TrioCase08 = ProjectM.Terrain.BlockCorners.Archetype_TrioCase08
		    System.Int64 local29 = 1
		    return local29
		    ProjectM.Terrain.BlockCorners archetype_TrioCase09 = ProjectM.Terrain.BlockCorners.Archetype_TrioCase09
		    System.Int64 local31 = 1
		    return local31
		endif
        
		ulong local32 = 0
		cornerValues.C0 = local32
		return local32
		 += 


