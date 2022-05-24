Type: ChunkRange


	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkRange
	System.Void UpdateChunkRange(System.Int32 chunkCountInQuery, System.Int32 frameRate, System.Single updateFrequency)

		if (chunkCountInQuery != 0)
		    System.Int32 _Count = this._Count

		    if (_Count > 0)
		         += _Count
		        this._StartIndex = chunkCountInQuery
		    endif
            
		    ulong local5 = 0

		    Unity.Assertions.Assert.IsTrue(_Count) //(Boolean condition)
		    this._TotalChunkCount = chunkCountInQuery
		    this._Count = Math
		    return
		endif
        
		this._Count = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkRange
	System.Void UpdateChunkRange(System.Int32 chunkCountInQuery, System.Int32 maxChunksPerFrame)

		if (chunkCountInQuery != 0)
		    System.Int32 _Count = this._Count

		    if (_Count > 0)
		         += _Count
		        this._StartIndex = chunkCountInQuery
		    endif
            
		    System.Boolean local4 = maxChunksPerFrame > 0

		    Unity.Assertions.Assert.IsTrue(local4) //(Boolean condition)
		    if (chunkCountInQuery >= maxChunksPerFrame) chunkCountInQuery = maxChunksPerFrame
		    this._TotalChunkCount = chunkCountInQuery
		    this._Count = chunkCountInQuery
		    return
		endif
        
		ulong local7 = 0
		this._Count = local7
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkRange
	System.Boolean ExecuteChunk(System.Int32 chunkIndex)
		System.Int32 _Count = this._Count
		_Count += constant1
		System.Int32 _TotalChunkCount = this._TotalChunkCount

		if (_Count < _TotalChunkCount)

		    if (chunkIndex < constant1)
		        ulong local4 = 0
		        return local4
		    endif
            
		    System.Boolean local5 = chunkIndex < _Count
		    return local5
		endif
        

		if (chunkIndex >= chunkIndex)
            goto INSN_185E85CA0
        endif
		System.Int64 local6 = 1
		return local6

		INSN_185E85CA0:
		System.Boolean local7 = chunkIndex <= constant1
		return local7


