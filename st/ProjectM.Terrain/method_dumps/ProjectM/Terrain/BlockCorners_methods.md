Type: BlockCorners


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockCorners
	System.Void .ctor(System.UInt16 c0, System.UInt16 c1, System.UInt16 c2, System.UInt16 c3)
		this.C3 = 0
		this.C0 = c0
		this.C1 = c1
		this.C2 = c2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockCorners
	System.Boolean Equals(ProjectM.Terrain.BlockCorners other)

		if (constant1 == other)

		    if (this.C1 == other)

		        if (this.C2 == other)
		            System.Boolean local2 = this.C3 == other
		            return local2
		        endif
                
		        ulong local3 = 0
		        return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockCorners
	System.Boolean Equals(System.Object obj)

		if (obj != 0)

		    if (obj != 0)
		        local3 = obj

		        if (constant10 == local3)

		            if (this.C1 == local3)

		                if (this.C2 == local3)
		                    System.Boolean local4 = this.C3 == local3
		                    return local4
		                endif
                        
		                ulong local5 = 0
		                return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockCorners
	System.Int32 GetHashCode()
		System.UInt16 uInt16 = this.C3
		System.Int64 local2 = uInt16 * 100
		System.UInt16 uInt162 = this.C2
		local2 += uInt162
		System.UInt16 uInt163 = this.C1
		System.Int64 local5 = local2 * 100
		local5 += uInt163
		System.Int64 local6 = local5 * 100
		local6 += constant3

		System.Int32 hashCode = .GetHashCode()
		return hashCode



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockCorners
	static System.Boolean op_Equality(ProjectM.Terrain.BlockCorners obj1, ProjectM.Terrain.BlockCorners obj2)

		if (obj1 == obj2)

		    if (obj1 == obj2)

		        if (obj1 == obj2)
		            System.Boolean local2 = obj1 == obj2
		            return local2
		        endif
                
		        ulong local3 = 0
		        return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockCorners
	static System.Boolean op_Inequality(ProjectM.Terrain.BlockCorners obj1, ProjectM.Terrain.BlockCorners obj2)

		if (obj1 == obj2)

		    if (obj1 == obj2)

		        if (obj1 == obj2)
		            System.Boolean local2 = obj1 != obj2
		            return local2
		        endif
                
		        return True



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockCorners
	ProjectM.Terrain.TerrainBlockType ToBlockType(System.UInt16 blockTypeCount)
		System.UInt16 uInt16 = this.C3

		if (uInt16 < blockTypeCount)
		    System.UInt16 uInt162 = this.C2

		    if (uInt162 >= blockTypeCount)
                goto INSN_181803E6C
            endif
		    System.UInt16 uInt163 = this.C1
		    System.UInt16 local5 = blockTypeCount * blockTypeCount

		    if (uInt163 >= blockTypeCount)
                goto INSN_181803E33
            endif

		    if (constant9 >= blockTypeCount)
                goto INSN_181803DFA
            endif
		    System.UInt16 local6 = blockTypeCount * uInt162
		    blockTypeCount += uInt163
		    System.UInt16 local7 = blockTypeCount * local5
		    local7 += uInt16
		    local6 += local7
		    return local6
		endif
        
		System.ArgumentException argumentException = new System.ArgumentException()

		argumentException..ctor()

		INSN_181803DFA:
		System.ArgumentException argumentException2 = new System.ArgumentException()

		argumentException2..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockCorners
	ProjectM.Terrain.BlockCorners RotateClockwise()
		System.UInt16 uInt16 = this.C1
		System.UInt16 uInt162 = this.C2
		System.UInt16 uInt163 = this.C3
		return uInt16



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockCorners
	ProjectM.Terrain.TerrainBaseBlockType ToBaseBlockType(System.Byte maxBlockLevel)

		ProjectM.Terrain.TerrainBlockType terrainBlockType = this.ToBlockType(maxBlockLevel) //(UInt16 blockTypeCount)
		return terrainBlockType



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockCorners
	static System.Void .cctor()
		ulong local0 = 0
		ProjectM.Terrain.BlockCorners.Archetype_BaseBlock = local0
		ProjectM.Terrain.BlockCorners.Archetype_DuoCase01_StraightWall = BlockCorners
		ProjectM.Terrain.BlockCorners.Archetype_DuoCase02_Corner1 = BlockCorners
		ProjectM.Terrain.BlockCorners.Archetype_DuoCase03_Corner2 = BlockCorners
		ProjectM.Terrain.BlockCorners.Archetype_DuoCase04_DoubleCorner = BlockCorners
		ProjectM.Terrain.BlockCorners.Archetype_TrioCase01 = BlockCorners
		ProjectM.Terrain.BlockCorners.Archetype_TrioCase02 = BlockCorners
		ProjectM.Terrain.BlockCorners.Archetype_TrioCase03 = BlockCorners
		ProjectM.Terrain.BlockCorners.Archetype_TrioCase04 = BlockCorners
		ProjectM.Terrain.BlockCorners.Archetype_TrioCase05 = BlockCorners
		ProjectM.Terrain.BlockCorners.Archetype_TrioCase06 = BlockCorners
		ProjectM.Terrain.BlockCorners.Archetype_TrioCase07 = BlockCorners
		ProjectM.Terrain.BlockCorners.Archetype_TrioCase08 = BlockCorners
		ProjectM.Terrain.BlockCorners.Archetype_TrioCase09 = BlockCorners
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockCorners
	static System.Void <ToBlockType>g__AddDigit|24_0(System.UInt64& targetValue, System.UInt64& power, System.UInt64 digitValue, System.UInt16 numberBase)

		if (digitValue < numberBase)
		    power.m_value = constant2
		    return
		endif
        
		System.ArgumentException argumentException = new System.ArgumentException()

		argumentException..ctor()


