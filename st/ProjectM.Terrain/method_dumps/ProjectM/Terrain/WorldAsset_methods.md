Type: WorldAsset


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldAsset
	System.Void ResizeChunks()
		System.Int32 int32 = this.ChunkCount.y

		if (this.Chunks != 0)

		    System.Array.Resize<ProjectM.Terrain.WorldAsset/Chunk>()
		else
		    ProjectM.Terrain.WorldAsset/Chunk[] local2 = new ProjectM.Terrain.WorldAsset/Chunk[int32]
		    this.Chunks = local2
		endif
        
		ulong local3 = 0

		if (this.ChunkCount <= local3)
            goto INSN_1811F1330
        endif
		ulong local4 = 0

		if ( <= local4)
            goto INSN_1811F1314
        endif
		Unity.Mathematics.int2 chunkCount = this.ChunkCount
		ProjectM.Terrain.WorldAsset/Chunk[] chunks = this.Chunks
		Unity.Mathematics.int2 local7 = chunkCount * local4
		local7 += local3
		System.Int32 local8 = local7.x
		ProjectM.Terrain.WorldAsset/Chunk chunk = chunks[local8]
		chunk.ChunkX = local3
		chunk.ChunkY = local4
		ProjectM.Terrain.WorldAsset/Chunk[] chunks2 = this.Chunks
		throw new System.IndexOutOfRangeException()
		local4 += 1

		INSN_1811F1314:
		local3 += 1

		INSN_1811F1330:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldAsset
	System.Boolean TryGetChunkData(Unity.Mathematics.int2 coordinate, ProjectM.Terrain.WorldAsset/Chunk& data)
		ProjectM.Terrain.WorldAsset/Chunk[] chunks = this.Chunks
		ulong local4 = 0
		ulong local5 = 0

		while (local5 < chunks.Length)
		    ProjectM.Terrain.WorldAsset/Chunk chunk = chunks[local4]

		    Unity.Mathematics.int2 chunkCoordinate = chunk.ChunkCoordinate

		    if (chunkCoordinate == coordinate)

		        if (chunkCoordinate == coordinate)
                    goto INSN_1811F13DD
                endif
		    endif
            
		    ProjectM.Terrain.WorldAsset/Chunk[] chunks2 = this.Chunks
		    local4 += 1
		    local5 = local4
		endwhile
        
		goto INSN_1811F1408
        
		data. = chunk
		return True

		INSN_1811F1408:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldAsset
	System.Void .ctor()

		base..ctor()
		return


