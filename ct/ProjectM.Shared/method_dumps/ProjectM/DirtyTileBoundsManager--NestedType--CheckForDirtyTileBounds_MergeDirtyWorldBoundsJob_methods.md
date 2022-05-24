Type: CheckForDirtyTileBounds_MergeDirtyWorldBoundsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.DirtyTileBoundsManager/CheckForDirtyTileBounds_MergeDirtyWorldBoundsJob
	System.Void Execute()
		ulong local1 = 0
		ulong local2 = 0

		.Clear()

		System.Int32 length = this.Length

		if (length != 0)
		    System.Int32 1 = 1
		    System.Int64 local4 = 0x640
		    System.Int32 2 = 2

		    ..ctor(local4, 2, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)

		    System.Int32 length2 = this.Length

		    if (length2 > 0)

		        T item = .Item

		        if (this.TileTypes != constant25)
		              = .
		            System.Int32 2 = 2

		            Unity.Collections.NativeArray`1<ProjectM.Terrain.TerrainChunk/Intersection> intersectingChunks = ProjectM.Terrain.TerrainChunk.GetIntersectingChunks()

		            if (intersectingChunks > 0)
		                System.Void* local12 = intersectingChunks.m_Buffer

		                System.Boolean isWithinWorldLimit = .IsWithinWorldLimit()

		                if (isWithinWorldLimit != False)

		                    .Add()

		                    [instruction error - managed method being called is null]

		                    [instruction error - managed method being called is null]
		                endif
                        

		                if (isWithinWorldLimit == False)
		                endif
                        
		                local2 += 1

		                System.Int32 length3 = this.Length
		            endif
                    
		            Unity.Collections.NativeMultiHashMap`2<ProjectM.Terrain.TerrainChunk,ProjectM.BoundsMinMax> boundsToMergeByChunk = this.BoundsToMergeByChunk

		            NativeHashMapExtensions.GetUniqueKeyArray<ProjectM.Terrain.TerrainChunk, ProjectM.BoundsMinMax>()

		            System.Boolean boolean = .TryGetFirstValue()

		            if (boolean == False)
                        goto INSN_181CE81B8
                    endif

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            .Add(local1) //(T& value)

		            System.Boolean boolean2 = .TryGetNextValue()

		            if (boolean2 != False)
                        goto INSN_181CE8110
                    endif

		            ProjectM.BoundsMinMax boundsMinMax = ProjectM.BoundsMinMax.Combine()

		            System.Boolean boolean3 = .TryGetNextValue(local1, local1) //(TValue& item, NativeMultiHashMapIterator`1& it)

		            if (boolean3 == False)
                        goto INSN_181CE81A3
                    endif

		            INSN_181CE81A3:

		            .Add()

		            INSN_181CE81B8:
		            local2 += 1
		            local2 += 8
		        endif
                
		        return


