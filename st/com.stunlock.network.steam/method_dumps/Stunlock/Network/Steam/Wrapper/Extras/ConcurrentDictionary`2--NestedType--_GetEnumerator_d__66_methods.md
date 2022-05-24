Type: <GetEnumerator>d__66


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2/<GetEnumerator>d__66
	System.Void .ctor(System.Int32 <>1__state)

		this.System.IDisposable.Dispose()
		this.<>1__state = <>1__state
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2/<GetEnumerator>d__66
	System.Void System.IDisposable.Dispose()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2/<GetEnumerator>d__66
	System.Boolean MoveNext()
		System.Int32 local1 = this.<>1__state
		ulong local2 = 0

		if (local1 == 0)
		      = this.
		    this.<>1__state = 4294967295
		      = local1.
		    this. = il2cppMethodInfo
		    this.<node>5__4 = local2
		else

		    if (local1 == 1)
		          = this.
		        this.<>1__state = 4294967295

		        if ( == 0)
		            ulong local3 = 0
		            this. = local2
		            Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2/Node<TKey,TValue> local4 = this.<node>5__4
		        endif
                
		          = this.

		        if (local4 >= )
                    goto INSN_182374DA6
                endif
		        ulong local5 = 0

		        System.Threading.Thread.MemoryBarrier()
		          = this.
		        Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2/Node<TKey,TValue> local6 = this.<node>5__4
		    endif
            
		    ulong local7 = 0

		    [instruction error - managed method being called is null]



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2/<GetEnumerator>d__66
	System.Collections.Generic.KeyValuePair`2<TKey,TValue> System.Collections.Generic.IEnumerator<System.Collections.Generic.KeyValuePair<TKey,TValue>>.get_Current()
		this. = constant1
		return this



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2/<GetEnumerator>d__66
	System.Void System.Collections.IEnumerator.Reset()
		System.NotSupportedException notSupportedException = new System.NotSupportedException()

		notSupportedException..ctor()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2/<GetEnumerator>d__66
	System.Object System.Collections.IEnumerator.get_Current()


