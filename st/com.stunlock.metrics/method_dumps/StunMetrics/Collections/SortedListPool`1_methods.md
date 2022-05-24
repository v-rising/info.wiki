Type: SortedListPool`1


	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SortedListPool`1
	System.UInt32 get_ArrayInstanceLength()
		System.UInt32 _SegmentSize = this._SegmentSize
		return _SegmentSize



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SortedListPool`1
	System.Void .ctor(System.UInt32 segmentSize, System.Int32 segmentBufferCount)

		base..ctor()
		this._SegmentSize = segmentSize
		System.UInt32 local4 = segmentSize * segmentBufferCount
		T[] local5 = new T[local4]
		this._MegaArray = local5
		StunMetrics.Collections.ReferencePool`1<StunMetrics.Collections.SortedListPool`1/ArrayData<T>> referencePool = new StunMetrics.Collections.ReferencePool`1<StunMetrics.Collections.SortedListPool`1/ArrayData<T>>()
		ulong local7 = 0
		ulong local8 = 0

		referencePool..ctor(segmentBufferCount, local8, local7) //(Int32 , Boolean , Boolean )
		referencePool. = referencePool
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SortedListPool`1
	System.UInt32 GetMegaArrayIndex(StunMetrics.DataId arrayId, System.UInt32 index)
		 += index
		return constant1



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SortedListPool`1
	StunMetrics.DataId NewArray(System.Collections.Generic.IComparer`1<T> sorter, StunMetrics.Collections.CompareCollisionAction collisionAction)
		  = sorter.

		if ( != 0)
		      = sorter.

		    if ( == 1)
		    endif
            

		    if ( == 4)
                goto INSN_184CDC19C
            endif

		    if ( != 1)
                goto INSN_184CDC16B
            endif

		    INSN_184CDC16B:

		    if ( != 0)
                goto INSN_184CDC19C
            endif
		      = sorter.

		    if ( != 1)
                goto INSN_184CDC194
            endif

		    INSN_184CDC194:

		    INSN_184CDC19C:
		      = sorter.

		    if ( != 1)
                goto INSN_184CDC1BC
            endif

		    INSN_184CDC1BC:
		      = sorter.
		      = sorter.
		    this. = 
		    return this
		endif
        
		ulong local3 = 0
		this. = local3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SortedListPool`1
	System.UInt32 GetCount(StunMetrics.DataId arrayId)
		  = this.
		System.Byte generation = arrayId.Generation

		System.Boolean isValid = this.IsValid()

		if (isValid != False)
		      = this.
		      = .
		    System.Byte generation2 = arrayId.Generation

		    TResult tResult = .Get()
		    return tResult
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SortedListPool`1
	System.Void AddToArray(StunMetrics.DataId arrayId, T data)
		  = this.
		System.Byte generation = arrayId.Generation

		System.Boolean isValid = this.IsValid()

		if (isValid != False)
		      = this.
		    System.Byte generation2 = arrayId.Generation

		    StunMetrics.Collections.SortedListPool`1/ArrayData<T> copy = .GetCopy()

		    if (constant13 >= )
                goto INSN_184CDB0A1
            endif

		    if (copy != 0)
		        System.Byte generation3 = arrayId.Generation

		        System.UInt32 megaArrayIndex = this.GetMegaArrayIndex()

		        System.Int32 int32 = System.Array.BinarySearch()

		        if (local7 == 0)
                    goto INSN_184CDAFC3
                endif

		        if (local7 != 0)

		            if (local7 == 1)
		                System.Byte generation4 = arrayId.Generation
		                int32 -= megaArrayIndex

		                this.Insert()
		            endif
                    
		        endif
                
		    endif
            
		    return
		    throw new System.NullReferenceException()
		endif
        
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SortedListPool`1
	System.Void Insert(StunMetrics.DataId arrayId, System.UInt32 targetSubArrayIndex, System.UInt32 activeArraySize, T data)

		if ( != activeArraySize)
		    System.Byte generation = arrayId.Generation
		    ulong local6 = 0
		      = generation.
		      = arrayId.

		    if (targetSubArrayIndex < activeArraySize)
		        T[] _MegaArray = this._MegaArray
		        activeArraySize -= targetSubArrayIndex

		        System.Array.Copy()
		    endif
            
		    T[] _MegaArray2 = this._MegaArray
		    _MegaArray2. = 0
		      = this.
		      = generation.
		    T local10 = _MegaArray2[0]

		    if ( != 1)
                goto INSN_184CDBCE2
            endif

		    INSN_184CDBCE2:

		    if ( == 4)
                goto INSN_184CDBD3C
            endif
		      = generation.
		      = .

		    if ( != 1)
                goto INSN_184CDBD0B
            endif

		    INSN_184CDBD0B:

		    if ( != 0)
                goto INSN_184CDBD3C
            endif
		      = generation.
		      = .

		    if ( != 1)
                goto INSN_184CDBD34
            endif

		    INSN_184CDBD34:

		    INSN_184CDBD3C:
		      = generation.
		      = .

		    if ( != 1)
                goto INSN_184CDBD5C
            endif

		    INSN_184CDBD5C:
		    System.Byte generation2 = arrayId.Generation
		    System.UInt32 local12 = activeArraySize + 1
		      = .
		      = local6.
		      = generation2.
		    return
		endif
        
		System.Exception exception = new System.Exception()

		exception..ctor("Can't add any more to the array, it's too full!") //(String message)



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SortedListPool`1
	System.Void CopyArray(StunMetrics.DataId sourceArrayId, StunMetrics.DataId targetArrayId)

		System.Boolean isValid = this.IsValid(sourceArrayId) //(DataId )

		if (isValid != False)

		    System.Boolean isValid2 = this.IsValid(sourceArrayId) //(DataId )

		    if (isValid2 != False)
		          = this.

		        StunMetrics.Collections.SortedListPool`1/ArrayData<T> copy = .GetCopy(sourceArrayId) //(DataId )
		        T[] _MegaArray = this._MegaArray
		        ulong local10 = 0

		        System.UInt32 megaArrayIndex = this.GetMegaArrayIndex(sourceArrayId, local10) //(DataId , UInt32 )

		        System.UInt32 megaArrayIndex2 = this.GetMegaArrayIndex()

		        System.Array.Copy()
		          = this.
		          = .

		        megaArrayIndex.Do()
		          = this.
		          = .

		        megaArrayIndex.Do()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SortedListPool`1
	System.Void ChangeSorting(StunMetrics.DataId arrayId, StunMetrics.Collections.CompareCollisionAction collisionAction, System.Collections.Generic.IComparer`1<T> comparer)
		System.Int32 local4 = collisionAction.value__
		System.Byte generation = arrayId.Generation
		  = generation.
		  = collisionAction.

		if (generation != constant4)
		      = this.
		      = generation.
		      = this.

		    if ( == 1)
		    endif
            

		    if ( == 4)
                goto INSN_184CDB1DB
            endif
		      = generation.
		      = this.

		    if ( != 1)
                goto INSN_184CDB1AA
            endif

		    INSN_184CDB1AA:

		    if ( != 0)
                goto INSN_184CDB1DB
            endif
		      = generation.
		      = this.

		    if ( != 1)
                goto INSN_184CDB1D3
            endif

		    INSN_184CDB1D3:

		    INSN_184CDB1DB:
		      = generation.
		      = this.

		    if ( != 1)
                goto INSN_184CDB1FB
            endif

		    INSN_184CDB1FB:
		    System.Byte generation2 = arrayId.Generation
		      = generation.
		      = generation2.

		    if (comparer == 0)
                goto INSN_184CDB2DB
            endif
		    System.Byte generation3 = arrayId.Generation
		    ulong local8 = 0
		      = generation3.
		      = this.
		    System.Byte generation4 = arrayId.Generation
		      = local8.
		      = generation3.
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SortedListPool`1
	System.Void ResetArray(StunMetrics.DataId arrayId)
		System.Byte generation = arrayId.Generation

		System.Boolean isValid = this.IsValid()

		if (isValid != False)
		      = this.
		    System.Byte generation2 = arrayId.Generation
		      = .

		    .Do()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SortedListPool`1
	StunMetrics.Collections.SortedListPool`1/PooledArrayEnumerator<T> GetEnumerator(StunMetrics.DataId arrayId)
		  = arrayId.

		if ( == 1)
		endif
        

		if ( == 4)
            goto INSN_184CDBAF2
        endif
		  = this.

		if ( != 1)
            goto INSN_184CDBAC1
        endif

		INSN_184CDBAC1:

		if ( != 0)
            goto INSN_184CDBAF2
        endif
		  = this.

		if ( != 1)
            goto INSN_184CDBAEA
        endif

		INSN_184CDBAEA:

		INSN_184CDBAF2:
		  = this.

		if ( != 1)
            goto INSN_184CDBB12
        endif

		INSN_184CDBB12:
		  = arrayId.
		ulong local2 = 0
		  = local2.

		[instruction error - managed method being called is null]
		this. = local2
		this._MegaArray = local2
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SortedListPool`1
	System.Void ReturnArray(StunMetrics.DataId arrayId)
		  = this.
		System.Byte generation = arrayId.Generation

		this.Return()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SortedListPool`1
	System.Boolean IsValid(StunMetrics.DataId arrayId)
		  = this.
		System.Byte generation = arrayId.Generation

		System.Boolean isValid = this.IsValid()
		return isValid
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SortedListPool`1
	System.Void RemoveAt(StunMetrics.DataId arrayId, System.UInt32 index)
		System.Byte generation = arrayId.Generation

		System.Boolean isValid = this.IsValid()

		if (isValid != False)
		    System.Byte generation2 = arrayId.Generation

		    System.UInt32 count = this.GetCount()

		    if (index >= count)
                goto INSN_184CDC461
            endif
		    System.Byte generation3 = arrayId.Generation

		    System.UInt32 megaArrayIndex = this.GetMegaArrayIndex()
		    System.UInt32 local9 = count - 1

		    if (index != local9)

		        if (local9 > 0)
		            T[] _MegaArray = this._MegaArray
		            System.UInt32 local11 = megaArrayIndex + 1
		            index = count
		            index -= index

		            System.Array.Copy(_MegaArray, local11, _MegaArray, megaArrayIndex, index) //(Array sourceArray, Int32 sourceIndex, Array destinationArray, Int32 destinationIndex, Int32 length)
		        endif
                
		          = this.
		        System.Byte generation4 = arrayId.Generation
		        System.UInt32 local14 = count - 1
		          = .

		        index.Do()
		    endif
            
		    return
		    throw new System.NullReferenceException()

		    INSN_184CDC461:
		    System.Exception exception = new System.Exception()

		    exception..ctor("Tried to get an element outside of the array") //(String message)



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SortedListPool`1
	T GetArrayElement(StunMetrics.DataId arrayId, System.UInt32 index)
		System.Byte generation = arrayId.Generation

		System.Boolean isValid = this.IsValid()

		if (isValid != False)
		    System.Byte generation2 = arrayId.Generation

		    System.UInt32 count = this.GetCount()

		    if (index >= count)
                goto INSN_184CDB89D
            endif
		    System.Byte generation3 = arrayId.Generation
		    T[] _MegaArray = this._MegaArray

		    System.UInt32 megaArrayIndex = this.GetMegaArrayIndex()
		    T t = _MegaArray[megaArrayIndex]
		    return t
		endif
        
		throw new System.NullReferenceException()

		INSN_184CDB89D:
		System.Exception exception = new System.Exception()

		exception..ctor("Tried to get an element outside of the array") //(String message)


