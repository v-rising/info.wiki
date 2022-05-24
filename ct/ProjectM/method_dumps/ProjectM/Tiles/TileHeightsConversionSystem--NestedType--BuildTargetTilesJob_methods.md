Type: BuildTargetTilesJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileHeightsConversionSystem/BuildTargetTilesJob
	System.Void Execute()
		ulong local1 = 0

		if ( > local1)

		    this.Execute(local1) //(Int32 index)
		    local1 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileHeightsConversionSystem/BuildTargetTilesJob
	System.Void Execute(System.Int32 index)
		ulong local2 = 0
		//UNKNOWN CLASS OFFSET READ HERE

		ProjectM.BoundsMinMax boundsMinMax = ProjectM.Tiles.TileHeightsConversionSystem.AabbToHalfTileBounds()
		Unity.Mathematics.int2 totalHalfTileBoundsMin = this.TotalHalfTileBoundsMin
		System.Int32 local7 = totalHalfTileBoundsMin.x

		ProjectM.BoundsMinMax boundsMinMax2 = .Offset()

		if (local10 < constant7)

		    while (local12 < constant8)
		        local10 += local12
		         -= local12
		        local10 += 1
		    endwhile
            
		    goto INSN_181D015F6
            
		endif
        
		return


