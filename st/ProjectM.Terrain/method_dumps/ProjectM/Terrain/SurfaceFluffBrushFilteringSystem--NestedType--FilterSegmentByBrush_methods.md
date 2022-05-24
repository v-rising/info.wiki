Type: FilterSegmentByBrush


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffBrushFilteringSystem/FilterSegmentByBrush
	System.Void Execute(System.Int32 jobIndex)
		ulong local2 = 0

		System.Int32 length = .Length

		if (jobIndex < length)
		    ulong local6 = 0
		    System.Int64 local7 = 320

		    T item = .Item

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		        if (constant20 <= item2) Unity.Entities.BufferHeader* local14 = item2.m_Buffer
		        if (constant23 >= item2) Unity.Entities.BufferHeader* local16 = item2.m_Buffer

		        [instruction error - managed method being called is null]

		        if (local6 < local7)

		            if (local6 < local7)

		                System.Int32 int32 = ProjectM.Tiles.SpaceConversion.ChunkTileToIndex(local6, local6) //(Int32 x, Int32 y)

		                ProjectM.Terrain.SurfaceBrushPerTile item3 = .Item

		                .set_Item()
		                local6 += 1
		            endif
                    
		            local6 += 1
		        endif
                
		          = item2.
		        local16. = constant28
		          = item2.
		        local16. = 
		          = item2.
		        local16. = constant28
		          = item2.
		        local16. = 
		          = item2.
		        local16. = constant28
		          = item2.
		        local16. = 
		          = item2.
		        local16. = constant28
		        local16. = 

		        if (local6 != local7)
                    goto INSN_181081890
                endif
		        local16.Pointer = constant29

		        System.Int32 length2 = .Length
		    endif
            
		endif
        
		return


