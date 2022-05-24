Type: DictionaryEnumerator


	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2/DictionaryEnumerator
	System.Collections.DictionaryEntry get_Entry()

		if ( == 1)
		endif
        
		ulong local1 = 0

		if (local1 >= )
            goto INSN_181FD5FFB
        endif
		local1 += local1

		if ( == null)
            goto INSN_181FD6119
        endif
		local1 += 1

		INSN_181FD5FFB:
		  = local1.
		  = local1.

		if ( != 1)
            goto INSN_181FD6040
        endif

		INSN_181FD6040:

		if ( != 1)
            goto INSN_181FD607C
        endif

		INSN_181FD607C:

		if (local1 >= constant6)
            goto INSN_181FD60AD
        endif
		local1 += local1

		if (constant9 == )
            goto INSN_181FD6133
        endif
		local1 += 1

		INSN_181FD60AD:
		  = local1.
		ulong local4 = 0
		ulong local5 = 0

		[instruction error - managed method being called is null]
		this. = local5
		return this

		INSN_181FD6119:
		local1 += local1
		this += 

		INSN_181FD6133:
		 += constant11
		this += local4
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2/DictionaryEnumerator
	System.Object get_Key()
		System.Collections.Generic.IEnumerator`1<System.Collections.Generic.KeyValuePair`2<TKey,TValue>> m_enumerator = this.m_enumerator
		ulong local2 = 0

		if (local2 < local3)
		    local2 += local2

		    if (local2 == local3)
                goto INSN_181FD6759
            endif
		    local2 += 1
		endif
        
		  = local2.
		return constant11

		INSN_181FD6759:
		 += constant16
		 += 312
		 += constant7
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2/DictionaryEnumerator
	System.Object get_Value()
		System.Collections.Generic.IEnumerator`1<System.Collections.Generic.KeyValuePair`2<TKey,TValue>> m_enumerator = this.m_enumerator
		ulong local2 = 0

		if (local2 < local3)
		    local2 += local2

		    if (local2 == local3)
                goto INSN_181FD681C
            endif
		    local2 += 1
		endif
        
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		return constant2

		INSN_181FD681C:
		m_enumerator += m_enumerator
		 += 312
		 += constant7
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2/DictionaryEnumerator
	System.Object get_Current()

		System.Collections.DictionaryEntry entry = .get_Entry()
		return entry
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2/DictionaryEnumerator
	System.Void .ctor(StunCore.Concurrency.ConcurrentDictionary`2<TKey,TValue> dictionary)

		base..ctor()

		System.Collections.Generic.IEnumerator`1<System.Collections.Generic.KeyValuePair`2<TKey,TValue>> enumerator = dictionary.GetEnumerator()
		this.m_enumerator = enumerator
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2/DictionaryEnumerator
	System.Boolean MoveNext()
		System.Collections.Generic.IEnumerator`1<System.Collections.Generic.KeyValuePair`2<TKey,TValue>> m_enumerator = this.m_enumerator
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2/DictionaryEnumerator
	System.Void Reset()
		System.Collections.Generic.IEnumerator`1<System.Collections.Generic.KeyValuePair`2<TKey,TValue>> m_enumerator = this.m_enumerator
		throw new System.NullReferenceException()


