Type: DictionaryEnumerator


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2/DictionaryEnumerator
	System.Collections.DictionaryEntry get_Entry()

		if ( == 1)
		endif
        
		ulong local1 = 0

		if (local1 >= )
            goto INSN_181FD563B
        endif
		local1 += local1

		if ( == null)
            goto INSN_181FD5766
        endif
		local1 += 1

		INSN_181FD563B:
		  = local1.
		  = .

		if ( != 1)
            goto INSN_181FD5687
        endif

		INSN_181FD5687:

		if ( != 1)
            goto INSN_181FD56C3
        endif

		INSN_181FD56C3:

		if (local1 >= constant6)
            goto INSN_181FD56FA
        endif
		local1 += local1

		if (constant9 == )
            goto INSN_181FD5780
        endif
		local1 += 1

		INSN_181FD56FA:
		  = local1.
		ulong local5 = 0
		ulong local6 = 0

		[instruction error - managed method being called is null]
		this. = local6
		return this

		INSN_181FD5766:
		local3 += local3
		this += 

		INSN_181FD5780:
		 += constant11
		this += local5
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2/DictionaryEnumerator
	System.Object get_Key()
		System.Collections.Generic.IEnumerator`1<System.Collections.Generic.KeyValuePair`2<TKey,TValue>> m_enumerator = this.m_enumerator
		ulong local2 = 0

		if (local2 < local3)
		    local2 += local2

		    if (local2 == local3)
                goto INSN_181FD65B0
            endif
		    local2 += 1
		endif
        
		  = local2.
		return constant11

		INSN_181FD65B0:
		 += constant16
		 += 312
		 += constant7
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2/DictionaryEnumerator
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

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2/DictionaryEnumerator
	System.Object get_Current()

		System.Collections.DictionaryEntry entry = .get_Entry()
		return entry
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2/DictionaryEnumerator
	System.Void .ctor(Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2<TKey,TValue> dictionary)

		base..ctor()

		System.Collections.Generic.IEnumerator`1<System.Collections.Generic.KeyValuePair`2<TKey,TValue>> enumerator = dictionary.GetEnumerator()
		this.m_enumerator = enumerator
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2/DictionaryEnumerator
	System.Boolean MoveNext()
		System.Collections.Generic.IEnumerator`1<System.Collections.Generic.KeyValuePair`2<TKey,TValue>> m_enumerator = this.m_enumerator
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2/DictionaryEnumerator
	System.Void Reset()
		System.Collections.Generic.IEnumerator`1<System.Collections.Generic.KeyValuePair`2<TKey,TValue>> m_enumerator = this.m_enumerator
		throw new System.NullReferenceException()


