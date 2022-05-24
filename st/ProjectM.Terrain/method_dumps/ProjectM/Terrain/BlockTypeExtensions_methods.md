Type: BlockTypeExtensions


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockTypeExtensions
	static ProjectM.Terrain.TerrainBlockType RotateClockwise(ProjectM.Terrain.TerrainBlockType blockType, System.UInt16 blockTypeCount)

		ProjectM.Terrain.BlockCorners blockCorners = ProjectM.Terrain.BlockTypeExtensions.BlockTypeToCorners()

		ProjectM.Terrain.TerrainBlockType terrainBlockType = .ToBlockType(blockTypeCount) //(UInt16 blockTypeCount)
		return terrainBlockType



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockTypeExtensions
	static ProjectM.Terrain.BlockCorners BlockTypeToCorners(ProjectM.Terrain.TerrainBlockType blockType, System.UInt16 blockTypeCount)

		ProjectM.Terrain.BlockCorners blockCorners = ProjectM.Terrain.BlockTypeExtensions.BlockTypeToCorners()
		return blockCorners



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockTypeExtensions
	static ProjectM.Terrain.BlockCorners BlockTypeToCorners(System.UInt64 blockType, System.UInt16 blockTypeCount)
		ulong local2 = 0

		if (blockType != 0)
		else
		endif
        

		if (local2 == 0)
            goto INSN_1818055FE
        endif

		INSN_1818055FE:

		if (local2 == 0)
            goto INSN_181805616
        endif

		INSN_181805616:

		if (local2 == 0)
            goto INSN_181805637
        endif
		ulong local6 = 0
		return local6

		INSN_181805637:
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockTypeExtensions
	static System.Boolean TryGetBaseBlockType(ProjectM.Terrain.TerrainBlockType blockType, ProjectM.Terrain.TileTypeLookup fullTileTypeLookup, ProjectM.Terrain.TileTypeLookup baseTileTypeLookup, ProjectM.Terrain.TerrainBaseBlockType& baseType, System.Int32& levelDiff)

		System.UInt16 idCount = fullTileTypeLookup.IdCount

		ProjectM.Terrain.BlockCorners blockCorners = ProjectM.Terrain.BlockTypeExtensions.BlockTypeToCorners()
		  = fullTileTypeLookup.
		  = baseType.
		//UNKNOWN CLASS OFFSET READ HERE
		System.Int64 local9 = 0x7FFFFFFF

		if ( != 2)
		endif
        
		System.UInt64 local10 = blockType.value__

		if ( == 2)
            goto INSN_1818057DD
        endif

		INSN_1818057DD:

		if ( == 2)
            goto INSN_1818057FE
        endif

		INSN_1818057FE:

		if ( == 2)
            goto INSN_18180581E
        endif

		INSN_18180581E:
		local10.m_value = local10

		if (local10 == 0)
            goto INSN_181805856
        endif

		if ( == 2)
            goto INSN_18180583C
        endif
		 -= local10

		INSN_18180583C:

		if ( == 2)
            goto INSN_181805844
        endif
		blockType -= local10

		INSN_181805844:

		if ( == 2)
            goto INSN_18180584D
        endif
		 -= local10

		INSN_18180584D:

		if ( == 2)
            goto INSN_181805856
        endif
		 -= local10

		INSN_181805856:

		System.Boolean boolean = .TryGetValue()

		if (boolean == False)
            goto INSN_18180591B
        endif

		System.Boolean boolean2 = .TryGetValue()

		if (boolean2 == False)
            goto INSN_18180591B
        endif

		System.Boolean boolean3 = .TryGetValue()

		if (boolean3 == False)
            goto INSN_18180591B
        endif

		System.Boolean boolean4 = .TryGetValue()

		if (boolean4 == False)
            goto INSN_18180591B
        endif

		System.UInt16 idCount2 = baseTileTypeLookup.IdCount

		ProjectM.Terrain.TerrainBlockType terrainBlockType = baseTileTypeLookup.ToBlockType(idCount2) //(UInt16 blockTypeCount)
		baseType.value__ = terrainBlockType

		INSN_18180591B:
		ulong local21 = 0
		return local21



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockTypeExtensions
	static System.Boolean TryGetBlockType(ProjectM.Terrain.TerrainBaseBlockType baseBlockType, System.Int32 levelDiff, ProjectM.Terrain.TileTypeLookup fullTileTypeLookup, ProjectM.Terrain.TileTypeLookup baseTileTypeLookup, ProjectM.Terrain.TerrainBlockType& blockType)
		System.UInt32 local5 = baseBlockType.value__

		System.UInt16 idCount = baseTileTypeLookup.IdCount

		ProjectM.Terrain.BlockCorners blockCorners = ProjectM.Terrain.BlockTypeExtensions.BlockTypeToCorners(local5, idCount) //(UInt64 blockType, UInt16 blockTypeCount)
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		if (levelDiff != 0)

		    if ( != 2)
		        baseTileTypeLookup += levelDiff
		    endif
            

		    if ( == 2)
                goto INSN_181805A35
            endif
		     += levelDiff

		    INSN_181805A35:

		    if ( == 2)
                goto INSN_181805A4B
            endif
		    local5 += levelDiff

		    INSN_181805A4B:

		    if ( == 2)
                goto INSN_181805A61
            endif
		    baseTileTypeLookup += levelDiff
		endif
        

		System.Boolean boolean = .TryGetValue()

		if (boolean == False)
            goto INSN_181805B3D
        endif

		System.Boolean boolean2 = .TryGetValue()

		if (boolean2 == False)
            goto INSN_181805B3D
        endif

		System.Boolean boolean3 = .TryGetValue()

		if (boolean3 == False)
            goto INSN_181805B3D
        endif

		System.Boolean boolean4 = .TryGetValue()

		if (boolean4 == False)
            goto INSN_181805B3D
        endif

		System.UInt16 idCount2 = fullTileTypeLookup.IdCount

		ProjectM.Terrain.TerrainBlockType terrainBlockType = fullTileTypeLookup.ToBlockType(idCount2) //(UInt16 blockTypeCount)
		fullTileTypeLookup.PersistentTileTypeByIndex = terrainBlockType
		System.Int64 local18 = 1
		return local18

		INSN_181805B3D:
		ulong local19 = 0
		return local19



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockTypeExtensions
	static System.UInt16 <BlockTypeToCorners>g__GetDigit|2_0(System.UInt64& value, System.UInt16 numberBase)

		if (constant1 != 0)
		    ulong local3 = 0
		    value.m_value = constant1
		    return local3
		endif
        
		ulong local4 = 0
		return local4


