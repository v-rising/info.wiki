Type: <Enumerate>d__30


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/<Enumerate>d__30
	System.Void .ctor(System.Int32 <>1__state)

		this.System.IDisposable.Dispose()
		this.<>1__state = <>1__state
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/<Enumerate>d__30
	System.Void System.IDisposable.Dispose()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/<Enumerate>d__30
	System.Boolean MoveNext()
		System.Int32 <>1__state = this.<>1__state
		  = this.

		if (<>1__state <= 5)
		    this += constant2
		    ulong local2 = 0
		      = this.
		    this.<>1__state = 4294967295

		    if (this == )
		    else
		          = this.
		          = this.
		    endif
            

		    System.Int32 freezeOffset = this.get_FreezeOffset()
		     -= freezeOffset
		    this.<i>5__3 = 
		    Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1<T> <>4__this = this.<>4__this

		    if (<>4__this >= )
                goto INSN_183E28446
            endif
		      = this.
		      = freezeOffset.
		    this.<>4__this = this
		      = freezeOffset.
		    this.<i>5__3 = freezeOffset
		    this.<s>5__4 = this

		    if (this >= freezeOffset)
                goto INSN_183E28388
            endif
		    Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment<T> <s>5__4 = this.<s>5__4
		    this.<>1__state = 4294967295

		    if (<s>5__4 >= )
                goto INSN_183E28446
            endif
		      = this.

		    T itemWhenAvailable = <s>5__4.GetItemWhenAvailable()
		    <s>5__4. = itemWhenAvailable
		    System.Int64 local8 = 1
		    this.<>1__state = 1
		    this.<>1__state = 4294967295

		    INSN_183E28388:
		      = this.
		      = .
		    Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment<T> <s>5__42 = this.<s>5__4

		    if (<s>5__42 >= )
                goto INSN_183E283E9
            endif

		    T itemWhenAvailable2 = .GetItemWhenAvailable()
		    this.<>1__state = 2

		    INSN_183E283E9:
		    this.<s>5__4 = local2
		    Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment<T> <s>5__43 = this.<s>5__4
		    this.<>1__state = 4294967295

		    if (<s>5__43 >= )
                goto INSN_183E28446
            endif
		      = this.

		    T itemWhenAvailable3 = .GetItemWhenAvailable()
		    this.<>1__state = 3

		    INSN_183E28446:
		      = this.

		    if (itemWhenAvailable3 == )
                goto INSN_183E2859D
            endif
		      = this.
		    Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment<T> <s>5__44 = this.<s>5__4
		    this.<>1__state = 4294967295
		      = .
		      = this.

		    if (constant21 == )
                goto INSN_183E284D8
            endif

		    System.Int32 freezeOffset2 = .get_FreezeOffset()
		    this. = local2
		    <s>5__44 -= freezeOffset2
		    this.<s>5__4 = <s>5__44

		    INSN_183E284D8:
		      = this.
		    System.Int32 headHead = this.headHead

		    System.Int32 freezeOffset3 = .get_FreezeOffset()
		    headHead -= freezeOffset3
		    this.<s>5__4 = local2
		    this.headHead = headHead

		    T itemWhenAvailable4 = .GetItemWhenAvailable()
		    this.<>1__state = 4
		    Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment<T> <s>5__45 = this.<s>5__4
		    System.Int32 headHead2 = this.headHead
		    this.<>1__state = 4294967295

		    if (<s>5__45 >= headHead2)
                goto INSN_183E2859D
            endif
		      = this.

		    T itemWhenAvailable5 = .GetItemWhenAvailable()
		    this.<>1__state = 5
		else
		    ulong local26 = 0
		endif
        
		return local26
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/<Enumerate>d__30
	T System.Collections.Generic.IEnumerator<T>.get_Current()
		  = this.
		return 



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/<Enumerate>d__30
	System.Void System.Collections.IEnumerator.Reset()
		System.NotSupportedException notSupportedException = new System.NotSupportedException()

		notSupportedException..ctor()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/<Enumerate>d__30
	System.Object System.Collections.IEnumerator.get_Current()
		  = this.
		return 


