Type: Job_BlocksetTileWithLevel


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel
	System.Boolean IsValid()
		  = this.
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel
	System.Int32 GetHashCode()

		System.Int32 hashCode = this.GetHashCode()
		hashCode += 527
		System.Int64 local3 = hashCode * 31
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel
	System.Boolean Equals(System.Object obj)
		  = this.

		System.Boolean boolean = Equality.StandardEquals<ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel>()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel
	System.Boolean Equals(ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel other)

		System.Boolean boolean = ProjectM.AssetGuid.op_Equality()

		if (boolean == False)
		    return boolean
		endif
        
		System.Boolean local6 = this.Level == constant8
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel
	static ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel Create(ProjectM.Terrain.BlocksetTileType tileType, System.Int32 level)

		ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileType job_BlocksetTileType = ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileType.Create()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel
	System.Int32 CompareTo(ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel other)
		  = this.
		  = other.

		if (other == 0)

		    if ( == 0)
		        ulong local2 = 0
		        return local2
		    endif
            

		    if ( == 0)
                goto INSN_182B1CF84
            endif
		endif
        
		System.Boolean local3 = other == 0

		if ( != local3)
            goto INSN_182B1CF6E
        endif

		if (constant10 != other)
            goto INSN_182B1CF34
        endif

		if (constant11 != local3)
            goto INSN_182B1CF2C
        endif

		if (constant11 != other)
            goto INSN_182B1CF26
        endif

		if (constant11 == local3)
            goto INSN_182B1CF44
        endif

		INSN_182B1CF26:

		INSN_182B1CF2C:

		INSN_182B1CF34:

		System.Int32 int32 = local3.CompareTo(local3) //(Int32 value)

		if (int32 != 0)
            goto INSN_182B1CF89
        endif

		INSN_182B1CF44:

		System.Int32 int322 = local3.CompareTo(local3) //(Int32 value)
		return int322

		INSN_182B1CF6E:
		return -1

		INSN_182B1CF84:

		INSN_182B1CF89:
		return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel
	System.Int32 CompareGUID(ProjectM.AssetGuid p1, ProjectM.AssetGuid p2)

		if (constant1 == constant2)

		    if (constant4 == constant3)

		        if (constant3 == constant4)

		            if (constant4 == constant3)
		                ulong local3 = 0
		                return local3
		            endif
                    

		            System.Int32 int32 = .CompareTo()
		            return int32
		        endif
                

		        System.Int32 int322 = .CompareTo()
		        return int322
		    endif
            

		    System.Int32 int323 = .CompareTo()
		    return int323
		endif
        

		System.Int32 int324 = p1.CompareTo()
		return int324



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel
	ProjectM.Terrain.BlockCornerConfiguration ToCornerConfig()

		if ("{il2cpp array field il2cppMethodInfo->}" != 0)
		    this. = 
		    return this
		endif
        

		[instruction error - managed method being called is null]
		this. = 
		return this


