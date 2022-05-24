Type: PooledArrayEnumerator


	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SortedListPool`1/PooledArrayEnumerator
	System.Void .ctor(StunMetrics.Collections.SortedListPool`1<T> arrayPool, StunMetrics.DataId arrayId, System.UInt32 objectCount)
		this._ArrayPool = arrayPool
		System.Byte generation = arrayId.Generation

		if ( == 1)
		endif
        

		if ( != 1)
            goto INSN_182932213
        endif

		INSN_182932213:
		this. = generation
		System.Byte generation2 = arrayId.Generation
		this. = generation2
		this. = objectCount
		this. = 4294967295
		//UNKNOWN CLASS OFFSET READ HERE
		this. = constant12
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SortedListPool`1/PooledArrayEnumerator
	T get_Current()

		if ( != 0)
		      = this.
		      = this.

		    if (get_Current < )
		        //UNKNOWN CLASS OFFSET READ HERE
		          = this.
		         += il2cppMethodInfo
		        //UNKNOWN CLASS OFFSET READ HERE
		        return constant5
		    endif
            
		    ulong local1 = 0
		    return local1
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SortedListPool`1/PooledArrayEnumerator
	System.Void Dispose()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SortedListPool`1/PooledArrayEnumerator
	System.Object System.Collections.IEnumerator.get_Current()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SortedListPool`1/PooledArrayEnumerator
	System.Boolean MoveNext()

		if ( != 0)
		      = this.
		      = this.
		    System.Boolean local1 = this < this
		    return local1
		endif
        
		ulong local2 = 0
		return local2



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SortedListPool`1/PooledArrayEnumerator
	System.Void Reset()
		this. = 4294967295
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SortedListPool`1/PooledArrayEnumerator
	StunMetrics.Collections.SortedListPool`1/PooledArrayEnumerator<T> GetEnumerator()
		this._ArrayPool = constant1
		this. = 
		return this


