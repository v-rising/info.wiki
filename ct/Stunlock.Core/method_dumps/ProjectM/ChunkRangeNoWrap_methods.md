Type: ChunkRangeNoWrap


	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkRangeNoWrap
	System.Boolean UpdateChunkRange(System.Int32 chunkCountInQuery, System.Int32 frameRate, System.Single updateFrequency, System.Boolean resetRange)

		if (chunkCountInQuery != 0)

		    if ( == 0)
		        System.Int32 _Count = this._Count
		        System.Int32 local6 = chunkCountInQuery - 1
		        if (_Count >= local6) _Count = local6
		    else
		        ulong local7 = 0
		    endif
            
		    ulong local8 = 0
		    this._StartIndex = local7

		    Unity.Assertions.Assert.IsTrue()
		    this._TotalChunkCount = chunkCountInQuery
		    this._Count = Math
		    System.Int32 0 = 0
		    System.Boolean local12 = 0 <= chunkCountInQuery
		    return local12
		endif
        
		ulong local13 = 0
		this._Count = local13
		System.Int64 local14 = 1
		return local14



	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkRangeNoWrap
	System.Boolean ExecuteChunk(System.Int32 chunkIndex)
		System.Int32 _Count = this._Count
		System.Int32 _TotalChunkCount = this._TotalChunkCount

		if (chunkIndex < constant1)
		    ulong local4 = 0
		    return local4
		endif
        
		if (_Count >= _TotalChunkCount) _Count = _TotalChunkCount
		System.Boolean local5 = chunkIndex < _Count
		return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkRangeNoWrap
	System.Boolean RemainingChunk(System.Int32 chunkIndex)
		System.Int32 _Count = this._Count
		System.Boolean local3 = chunkIndex <= _Count
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkRangeNoWrap
	System.Void ResetRange()
		return


