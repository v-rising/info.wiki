Type: UpdateHeightTextureJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceTextureManager/UpdateHeightTextureJob
	System.Byte RemapHeightToByte(System.Single decompressedHeight, System.Single inMin, System.Single heightDiff)
		System.Single local4 = decompressedHeight * 255
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceTextureManager/UpdateHeightTextureJob
	System.Void Execute()
		ulong local1 = 0

		if ( > local1)
		    //UNKNOWN CLASS OFFSET READ HERE

		    System.Single single = ProjectM.Terrain.HeightOptimization.Decompress()

		    System.Byte byte = this.RemapHeightToByte(single, -50, 100) //(Single decompressedHeight, Single inMin, Single heightDiff)
		    System.Int32 1 = 1
		    local1 += 1
		endif
        
		return


