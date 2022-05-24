Type: EntityRange


	Generated Pseudocode:

	Declaring Type: ProjectM.EntityRange
	System.Int32 get_GlobalEnd()
		System.Int32 _TotalCountToIterate = this._TotalCountToIterate
		return _TotalCountToIterate



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityRange
	System.Void UpdateEntityRange(System.Int32 totalEntityCount, System.Int32 entitiesToProcessEachFrame)
		System.Int32 _TotalCountToIterate = this._TotalCountToIterate
		this._TotalEntityCount = totalEntityCount

		if (_TotalCountToIterate > 0)
		    _TotalCountToIterate += constant1
		    this._GlobalStartIndex = constant1
		endif
        
		_TotalCountToIterate = totalEntityCount
		if (totalEntityCount >= entitiesToProcessEachFrame) _TotalCountToIterate = entitiesToProcessEachFrame
		this._TotalCountToIterate = _TotalCountToIterate
		_TotalCountToIterate += constant1
		System.Boolean local4 = _TotalCountToIterate <= totalEntityCount
		this._WrapThisFrame = local4
		this._WrappedCount = constant1
		return
		this._WrappedCount = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityRange
	System.Boolean ExecuteChunk(System.Int32 firstEntityIndex, System.Int32 entitiesInChunk, System.Int32& chunkStartIndex, System.Int32& chunkCount)
		System.Int32 _TotalCountToIterate = this._TotalCountToIterate

		if (_TotalCountToIterate != 0)

		    if (this._WrapThisFrame != False)

		        if (firstEntityIndex < this._WrappedCount)
		            ulong local6 = 0
		            chunkStartIndex.m_value = local6
		            System.Int32 _WrappedCount = this._WrappedCount
		            _WrappedCount -= firstEntityIndex
		            if (_WrappedCount >= entitiesInChunk) _WrappedCount = entitiesInChunk
		            System.Int64 local8 = 1
		            return local8
		        endif
                

		        if (firstEntityIndex >= this)
                    goto INSN_185E85E77
                endif

		        if ( <= constant4)
                    goto INSN_185E85E77
                endif
		         -= firstEntityIndex
		        chunkStartIndex.m_value = constant4
		        this -= constant4
		        this -= firstEntityIndex
		        System.Int64 local10 = 1
		        return local10
		    endif
            
		    ulong local11 = 0
		    chunkStartIndex.m_value = local11
		    ulong local12 = 0
		    return local12



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityRange
	System.String ToString()

		if (this._WrapThisFrame == False)
		    System.Int32 _TotalCountToIterate = this._TotalCountToIterate
		    System.Int32 _TotalEntityCount = this._TotalEntityCount
		    if (_TotalEntityCount >= _TotalCountToIterate) _TotalEntityCount = _TotalCountToIterate

		    System.String string = System.String.Format()
		    return string
		endif
        
		System.Int32 _TotalCountToIterate2 = this._TotalCountToIterate
		System.Int32 _TotalEntityCount2 = this._TotalEntityCount
		if (_TotalEntityCount2 >= _TotalCountToIterate2) _TotalEntityCount2 = _TotalCountToIterate2
		System.Int32 _WrappedCount = this._WrappedCount

		System.String string2 = System.String.Format()
		return string2


