Type: SafeEnumerator


	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SafeDictionary`2/SafeEnumerator
	System.Void .ctor(System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> innerEnumerator, System.Threading.ReaderWriterLockSlim readWriteLock)
		System.Collections.Generic.KeyValuePair`2<TKey,TValue> current = innerEnumerator.current
		this.m_Inner = constant1
		System.Int32 getEnumeratorRetType = innerEnumerator.getEnumeratorRetType
		this. = current
		  = innerEnumerator.
		this. = getEnumeratorRetType
		this. = current
		this.m_Inner = readWriteLock



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SafeDictionary`2/SafeEnumerator
	System.Void Dispose()
		  = this.

		this.ExitReadLock()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SafeDictionary`2/SafeEnumerator
	System.Boolean MoveNext()

		[instruction error - managed method being called is null]
		return constant4



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SafeDictionary`2/SafeEnumerator
	System.Void System.Collections.IEnumerator.Reset()
		  = this.
		  = this.
		  = this.
		ulong local3 = 0

		if (local3 < )
		    local3 += local3

		    if ( == IEnumerator)
                goto INSN_1837D193D
            endif
		    local3 += 1
		endif
        
		return

		INSN_1837D193D:
		 += constant15
		 += 344
		 += constant14



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SafeDictionary`2/SafeEnumerator
	System.Collections.Generic.KeyValuePair`2<TKey,TValue> get_Current()

		if ( == 1)
		endif
        
		this.m_Inner = 
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SafeDictionary`2/SafeEnumerator
	System.Object System.Collections.IEnumerator.get_Current()
		  = this.
		  = this.
		return constant11


