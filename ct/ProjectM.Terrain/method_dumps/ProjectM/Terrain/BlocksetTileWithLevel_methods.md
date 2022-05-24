Type: BlocksetTileWithLevel


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlocksetTileWithLevel
	static ProjectM.Terrain.BlocksetTileWithLevel get_Invalid()
		ulong local0 = 0
		il2cppMethodInfo. = local0
		return il2cppMethodInfo



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlocksetTileWithLevel
	System.Void .ctor(ProjectM.Terrain.BlocksetTileType tileType, System.Int32 level)
		this.TileType = tileType
		this.Level = level
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlocksetTileWithLevel
	System.Int32 GetHashCode()

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean != False)
		    ulong local4 = 0
		    return local4
		endif
        
		//UNKNOWN CLASS OFFSET READ HERE
		  = boolean.

		[instruction error - managed method being called is null]
		System.Int32 level = this.Level

		[instruction error - managed method being called is null]
		System.Int64 local9 = constant16 * 31
		boolean += local9
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlocksetTileWithLevel
	System.Boolean Equals(System.Object obj)

		System.Boolean boolean = Equality.StandardEquals<ProjectM.Terrain.BlocksetTileWithLevel>()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlocksetTileWithLevel
	System.Boolean Equals(ProjectM.Terrain.BlocksetTileWithLevel other)

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean != False)

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality()

		    if (boolean2 != False)
		        return True
		    endif
            

		    System.Boolean boolean3 = UnityEngine.Object.op_Equality()

		    if (boolean3 != False)
                goto INSN_1832D58BB
            endif
		    return boolean3

		    INSN_1832D58BB:

		    [instruction error - managed method being called is null]
		    return boolean3



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlocksetTileWithLevel
	System.Boolean IsValid()

		System.Boolean boolean = UnityEngine.Object.op_Inequality()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlocksetTileWithLevel
	System.String ToString()

		System.Boolean boolean = UnityEngine.Object.op_Inequality()

		if (boolean == False)
		    return "<Invalid>"
		endif
        
		//UNKNOWN CLASS OFFSET READ HERE
		System.Int32 level = this.Level

		System.String string = System.String.Format()
		return string
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlocksetTileWithLevel
	System.Int32 CompareTo(ProjectM.Terrain.BlocksetTileWithLevel other)

		System.Boolean boolean = UnityEngine.Object.op_Inequality()

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality()

		if (boolean == False)

		    if (boolean2 == False)
		        ulong local10 = 0
		        return local10
		    endif
            

		    if (boolean2 == False)
                goto INSN_1832D57A6
            endif
		endif
        

		if (boolean2 != False)
            goto INSN_1832D5796
        endif
		//UNKNOWN CLASS OFFSET READ HERE
		  = .

		System.Int32 int32 = System.String.Compare()

		if (int32 != 0)
            goto INSN_1832D57AB
        endif

		System.Int32 int322 = .CompareTo()
		return int322

		INSN_1832D5796:
		return -1

		INSN_1832D57A6:

		INSN_1832D57AB:
		return 1
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlocksetTileWithLevel
	UnityEngine.Color GetEditorColor(System.Boolean modifyByHeight)
		ulong local2 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality()

		if (boolean == False)

		    UnityEngine.Color magenta = UnityEngine.Color.magenta
		    this.TileType = constant11
		else

		    if (il2cppMethodInfo == 0)
		        //UNKNOWN CLASS OFFSET READ HERE
		    else
		          = modifyByHeight.
		        //UNKNOWN CLASS OFFSET READ HERE
		        //UNKNOWN CLASS OFFSET READ HERE
		        ulong local8 = 0

		        if (constant12 == 0)
		            //UNKNOWN CLASS OFFSET READ HERE
		        endif
                

		        [instruction error - managed method being called is null]

		        if (constant12 != 0)
                    goto INSN_1832D5AB8
                endif

		        INSN_1832D5AB8:

		        System.Boolean isNaN = System.Single.IsNaN(0x3F800000) //(Single f)

		        if (isNaN != False)
                    goto INSN_1832D5ACF
                endif

		        if (local8 <= 0x3F800000)
                    goto INSN_1832D5AD2
                endif

		        INSN_1832D5ACF:

		        INSN_1832D5AD2:
		        //UNKNOWN CLASS OFFSET READ HERE

		        ColorHSV colorHSV = ColorHSV.FromRGB()
		        //UNKNOWN CLASS OFFSET READ HERE

		        ColorHSV colorHSV2 = ColorHSV.FromRGB()

		        ColorHSV colorHSV3 = ColorHSV.Lerp()

		        UnityEngine.Color color = .ToRGB()
		    endif
            

		    UnityEngine.Color gamma = .gamma
		    this.TileType = constant36
		endif
        
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlocksetTileWithLevel
	ProjectM.Terrain.BlockCornerConfiguration ToCornerConfig()

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean == False)
		    //UNKNOWN CLASS OFFSET READ HERE
		else
		    ulong local4 = 0
		endif
        
		this.Level = local4
		return this
		throw new System.NullReferenceException()


