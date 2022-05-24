Type: UpdateChunkBindingsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceTextureManager/UpdateChunkBindingsJob
	System.Void Execute()
		ulong local1 = 0

		System.Int32 length = .Length

		if (length > 0)

		    ProjectM.Terrain.TerrainChunk item = .Item
		    System.Int32 currentFrame = this.CurrentFrame

		    ProjectM.Terrain.SurfaceAllocationState surfaceAllocationState = this.BumpRenderedChunk(item, currentFrame) //(TerrainChunk terrainChunk, Int32 currentFrame)
		    local1 += 1

		    System.Int32 length2 = .Length
		endif
        

		System.Int32 length3 = .Length

		if (length3 <= 0)
            goto INSN_1828CA9C8
        endif

		ProjectM.Terrain.TerrainChunk item2 = .Item
		System.Int32 currentFrame2 = this.CurrentFrame

		ProjectM.Terrain.SurfaceAllocationState surfaceAllocationState2 = this.TryAllocateNewChunk(item2, currentFrame2) //(TerrainChunk terrainChunk, Int32 currentFrame)
		System.Int32 local13 = surfaceAllocationState2.value__

		.set_Item(item2, local13) //(TKey key, TValue value)
		local1 += 1

		System.Int32 length4 = .Length

		INSN_1828CA9C8:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceTextureManager/UpdateChunkBindingsJob
	ProjectM.Terrain.SurfaceAllocationState BumpRenderedChunk(ProjectM.Terrain.TerrainChunk terrainChunk, System.Int32 currentFrame)

		System.Boolean boolean = this.TryGetValue()

		if (boolean == False)
		    return 3
		endif
        
		  = this.
		terrainChunk. = 0
		return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceTextureManager/UpdateChunkBindingsJob
	ProjectM.Terrain.SurfaceAllocationState TryAllocateNewChunk(ProjectM.Terrain.TerrainChunk terrainChunk, System.Int32 currentFrame)

		if (terrainChunk <= 39)

		    if (terrainChunk <= 39)

		        System.Boolean boolean = this.TryGetValue()

		        if (boolean == False)

		            System.Int32 count = this.Count

		            if (count == 0)
		                  = this.
		                ulong local6 = 0
		                ulong local7 = 0

		                if (TryGetValue > 0)
		                      = this.
		                    System.Int32 0 = 0

		                    if ( < 0x7FFFFFFF)
		                    endif
                            
		                    local7 += 1
		                endif
                        

		                if (0x7FFFFFFF == currentFrame)
                            goto INSN_1828CAB06
                        endif
		                System.Int32 0 = 0
		                  = this.

		                System.Boolean boolean2 = this.DeallocateChunk()

		                if (boolean2 == False)
                            goto INSN_1828CAB69
                        endif

		                INSN_1828CAB06:
		                return 4
		            endif
                    
		            System.Int32 currentFrame = this.CurrentFrame

		            System.Byte byte = this.AllocateChunk(terrainChunk, currentFrame) //(TerrainChunk terrainChunk, Int32 currentFrame)
		            return 2
		        endif
                
		        return 1
		    endif
            
		    ulong local13 = 0
		    return local13

		    INSN_1828CAB69:
		    System.Exception exception = new System.Exception()

		    exception..ctor("Deallocate Oldest Chunk - Chunk wasn't active. Collections have become desynced") //(String message)


