Type: HeightOptimization


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.HeightOptimization
	static System.UInt16 Compress(System.Single height)
		System.Single local2 = height * 500
		height = local2

		System.Boolean isNaN = System.Single.IsNaN(height) //(Single f)

		if (isNaN == False)

		    if (local2 > 50000)
		    endif
            
		endif
        

		System.Boolean isNaN2 = System.Single.IsNaN(local2) //(Single f)
		ulong local6 = 0

		if (isNaN2 != False)
            goto INSN_1833C5A64
        endif

		if (local6 <= local2)
            goto INSN_1833C5A68
        endif

		INSN_1833C5A64:

		INSN_1833C5A68:
		return isNaN2



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.HeightOptimization
	static System.Single Decompress(System.UInt16 compressedHeight)
		System.Single local1 =  * 0.002
		return local1


