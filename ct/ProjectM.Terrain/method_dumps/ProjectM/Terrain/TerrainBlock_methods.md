Type: TerrainBlock


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainBlock
	ProjectM.Terrain.GridSize ProjectM.Terrain.IRawBlock.get_GridSize()
		ProjectM.Terrain.GridSize gridSize = this.GridSize
		return gridSize



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainBlock
	ProjectM.Terrain.BlockCornerConfiguration ProjectM.Terrain.IRawBlock.get_Corner1()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainBlock
	ProjectM.Terrain.BlockCornerConfiguration ProjectM.Terrain.IRawBlock.get_Corner2()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainBlock
	ProjectM.Terrain.BlockCornerConfiguration ProjectM.Terrain.IRawBlock.get_Corner3()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainBlock
	ProjectM.Terrain.BlockCornerConfiguration ProjectM.Terrain.IRawBlock.get_Corner4()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainBlock
	System.Void SetCornerType(Unity.Mathematics.int2 corner, ProjectM.Terrain.BlockCornerConfiguration cornerData)
		Unity.Mathematics.int2 c1_Coord = ProjectM.Terrain.TerrainBlock.C1_Coord

		if (corner == c1_Coord)

		    if (constant11 == c1_Coord)
		        System.Int32 level = cornerData.Level
		        this.Corner1.Level = level
		    endif
            
		    Unity.Mathematics.int2 c2_Coord = ProjectM.Terrain.TerrainBlock.C2_Coord

		    if (corner != c2_Coord)
                goto INSN_182A2C51E
            endif

		    if (constant11 != c2_Coord)
                goto INSN_182A2C51E
            endif
		    System.Int32 level2 = cornerData.Level
		    this.Corner2.Level = level2

		    INSN_182A2C51E:
		    Unity.Mathematics.int2 c3_Coord = ProjectM.Terrain.TerrainBlock.C3_Coord

		    if (corner != c3_Coord)
                goto INSN_182A2C569
            endif

		    if (constant11 != c3_Coord)
                goto INSN_182A2C569
            endif
		    System.Int32 level3 = cornerData.Level
		    this.Corner3.Level = level3

		    INSN_182A2C569:
		    Unity.Mathematics.int2 c4_Coord = ProjectM.Terrain.TerrainBlock.C4_Coord

		    if (corner != c4_Coord)
                goto INSN_182A2C5AD
            endif

		    if (constant11 != c4_Coord)
                goto INSN_182A2C5AD
            endif
		    System.Int32 level4 = cornerData.Level
		    this.Corner4.Level = level4

		    INSN_182A2C5AD:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainBlock
	System.Boolean IsValid()

		System.Boolean isValid = .IsValid()

		if (isValid != False)

		    System.Boolean isValid2 = .IsValid()

		    if (isValid2 != False)

		        System.Boolean isValid3 = .IsValid()

		        if (isValid3 != False)

		            System.Boolean isValid4 = .IsValid()
		            return isValid4
		        endif
                
		        ulong local9 = 0
		        return local9



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainBlock
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.WorldType[] local4 = new ProjectM.WorldType[1]
		local4[0] = 4

		ProjectM.ConversionUtilities.StripEntityFromWorldsExcept(dstManager, entity, local4) //(EntityManager dstManager, Entity entity, WorldType[] worlds)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainBlock
	System.Void .ctor()
		this.GridSize = 10
		this.SpawnRateFactor = 1

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainBlock
	static System.Void .cctor()
		ulong local0 = 0
		ProjectM.Terrain.TerrainBlock.C1_Coord = local0
		ProjectM.Terrain.TerrainBlock.C2_Coord = local1
		ProjectM.Terrain.TerrainBlock.C3_Coord = local2
		ProjectM.Terrain.TerrainBlock.C4_Coord = local0
		return


