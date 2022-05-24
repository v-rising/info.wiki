Type: ArrayPool`1


	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ArrayPool`1
	System.UInt32 get_ArrayInstanceLength()
		System.UInt32 _SegmentSize = this._SegmentSize
		return _SegmentSize



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ArrayPool`1
	System.Void .ctor(System.UInt32 segmentSize, System.Int32 segmentBufferCount)

		if (constant1 == 0)
		endif
        
		ulong local3 = 0

		base..ctor()
		this._SegmentSize = segmentSize
		System.UInt32 local4 = segmentSize * segmentBufferCount
		T[] local5 = new T[local4]
		this._MegaArray = local5
		ulong local6 = 0
		ulong local7 = 0
		ulong local8 = 0

		..ctor(segmentBufferCount, local8, local7) //(Int32 capacity, Boolean resizable, Int32 minFreeIndices)



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ArrayPool`1
	System.UInt32 GetMegaArrayIndex(StunMetrics.DataId arrayId, System.UInt32 index)
		 += index
		return constant1



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ArrayPool`1
	StunMetrics.DataId NewArray()

		StunMetrics.DataId dataId = StunMetrics.DataId.GetDataId()
		System.Byte generation = dataId.Generation
		this. = generation
		return this



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ArrayPool`1
	System.Boolean IsValid(StunMetrics.DataId arrayId)
		System.Byte local2 = arrayId.Generation

		if ( == 0)
		    ulong local3 = 0
		    return local3
		endif
        



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ArrayPool`1
	System.Boolean IsValidIndex(System.UInt32 index)

		System.UInt32 arrayInstanceLength = this.get_ArrayInstanceLength()
		return arrayInstanceLength
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ArrayPool`1
	System.Void SetElementAt(StunMetrics.DataId arrayId, System.UInt32 index, T data)
		System.Byte generation = arrayId.Generation
		  = generation.
		  = index.

		if (generation != constant4)
		    System.Byte generation2 = arrayId.Generation
		    T[] _MegaArray = this._MegaArray
		      = generation2.
		    System.UInt32 _SegmentSize = this._SegmentSize
		    _SegmentSize += 4
		    this. = data
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ArrayPool`1
	T GetElementAt(StunMetrics.DataId arrayId, System.UInt32 index)
		System.Byte generation = arrayId.Generation

		System.Boolean isValid = this.IsValid()

		if (isValid != False)

		    System.Boolean isValidIndex = this.IsValidIndex(index) //(UInt32 )

		    if (isValidIndex == False)
                goto INSN_183932356
            endif
		    System.Byte generation2 = arrayId.Generation
		    T[] _MegaArray = this._MegaArray

		    System.UInt32 megaArrayIndex = this.GetMegaArrayIndex()
		    T t = _MegaArray[megaArrayIndex]
		    return t
		endif
        
		throw new System.NullReferenceException()

		INSN_183932356:
		System.Exception exception = new System.Exception()

		exception..ctor("Tried to get an element outside of the array") //(String message)



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ArrayPool`1
	System.Void CopyArray(StunMetrics.DataId sourceArrayId, StunMetrics.DataId targetArrayId)
		System.Byte generation = sourceArrayId.Generation

		System.Boolean isValid = this.IsValid()

		if (isValid != False)
		    System.Byte generation2 = targetArrayId.Generation

		    System.Boolean isValid2 = this.IsValid()

		    if (isValid2 != False)
		        System.Byte generation3 = sourceArrayId.Generation
		        T[] _MegaArray = this._MegaArray

		        System.UInt32 megaArrayIndex = this.GetMegaArrayIndex()
		        System.Byte generation4 = targetArrayId.Generation
		        T[] _MegaArray2 = this._MegaArray

		        System.UInt32 megaArrayIndex2 = this.GetMegaArrayIndex()

		        System.UInt32 arrayInstanceLength = this.get_ArrayInstanceLength()

		        System.Array.Copy(_MegaArray, megaArrayIndex, _MegaArray2, megaArrayIndex2, arrayInstanceLength) //(Array sourceArray, Int32 sourceIndex, Array destinationArray, Int32 destinationIndex, Int32 length)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ArrayPool`1
	System.Void SortArray(StunMetrics.DataId arrayId, System.Collections.Generic.IComparer`1<T> comparer, System.UInt32 start, System.UInt32 length)
		System.Byte local5 = arrayId.Generation
		  = local5.
		  = comparer.

		if (local5 != constant4)
		      = local5.



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ArrayPool`1
	System.Void ResetArray(StunMetrics.DataId arrayId)
		System.Byte generation = arrayId.Generation

		System.Boolean isValid = this.IsValid()

		if (isValid != False)
		    System.Byte generation2 = arrayId.Generation
		    T[] _MegaArray = this._MegaArray

		    System.UInt32 megaArrayIndex = this.GetMegaArrayIndex()

		    System.UInt32 arrayInstanceLength = this.get_ArrayInstanceLength()

		    System.Array.Clear(_MegaArray, megaArrayIndex, arrayInstanceLength) //(Array array, Int32 index, Int32 length)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ArrayPool`1
	System.Void ReturnArray(StunMetrics.DataId arrayId)
		System.Byte local2 = arrayId.Generation

		System.Boolean local3 = this.IsValid()

		if (local3 != False)
		    System.Byte local4 = arrayId.Generation

		    this.ResetArray()
		    System.Byte local5 = arrayId.Generation



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ArrayPool`1
	StunMetrics.Collections.ArrayPool`1/PooledArrayEnumerator<T> GetEnumerator(StunMetrics.DataId arrayId)
		ulong local2 = 0
		  = local2.
		  = arrayId.

		[instruction error - managed method being called is null]
		this. = local2
		this._MegaArray = local2
		return this
		throw new System.NullReferenceException()


