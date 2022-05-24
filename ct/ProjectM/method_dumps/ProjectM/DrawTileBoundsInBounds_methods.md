Type: DrawTileBoundsInBounds


	Generated Pseudocode:

	Declaring Type: ProjectM.DrawTileBoundsInBounds
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local5 = 0

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.TileBounds> worldTileBoundsType = this.WorldTileBoundsType

		Unity.Collections.NativeArray`1<ProjectM.TileBounds> nativeArray2 = .GetNativeArray<ProjectM.TileBounds>()

		System.Int32 count = chunk.Count

		if (count > 0)
		    ProjectM.BoundsMinMax bounds = this.Bounds

		    System.Boolean boolean = ProjectM.BoundsMinMax.Intersects()

		    if (boolean != False)

		        .Add()
		    endif
            
		    local5 += 1

		    System.Int32 count2 = chunk.Count
		endif
        
		return


