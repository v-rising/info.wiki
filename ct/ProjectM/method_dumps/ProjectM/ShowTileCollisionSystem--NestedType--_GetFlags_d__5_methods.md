Type: <GetFlags>d__5


	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTileCollisionSystem/<GetFlags>d__5
	System.Void .ctor(System.Int32 <>1__state)

		base..ctor()
		ulong local3 = 0
		this.<>1__state = <>1__state

		System.Int32 currentManagedThreadId = System.Environment.CurrentManagedThreadId
		this.<>l__initialThreadId = currentManagedThreadId
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTileCollisionSystem/<GetFlags>d__5
	System.Void System.IDisposable.Dispose()
		System.Int32 <>1__state = this.<>1__state

		if (<>1__state != -3)

		    if (<>1__state == 1)
		    endif
            

		    .<>m__Finally1()

		    if (constant4 != 0)
                goto INSN_181C18B30
            endif
		endif
        
		return

		INSN_181C18B30:



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTileCollisionSystem/<GetFlags>d__5
	System.Boolean MoveNext()
		System.Int32 <>1__state = this.<>1__state

		if (<>1__state == 0)
		    this.<>1__state = 4294967295
		    System.Enum input = this.input

		    System.Type type = input.GetType()

		    System.Array values = System.Enum.GetValues(type) //(Type enumType)

		    System.Collections.IEnumerator enumerator = values.GetEnumerator()
		    this.<>7__wrap1 = enumerator
		else

		    if (<>1__state == 1)
		    endif
            
		    this.<>1__state = 4294967293
		    ulong local11 = 0
		    System.Collections.IEnumerator <>7__wrap1 = this.<>7__wrap1

		    if (local11 < local13)
		        local11 += local11
		        local11 += 1
		    endif
            
		      = <>1__state.

		    if (<>1__state == 0)
                goto INSN_181C1898F
            endif
		    System.Collections.IEnumerator <>7__wrap12 = this.<>7__wrap1

		    if (local11 >= local16)
                goto INSN_181C188B7
            endif
		    local11 += local11
		    local11 += 1

		    INSN_181C188B7:
		      = local11.

		    if (local11 != 0)
                goto INSN_181C18916
            endif
		     += Enum
		    local11 += 312
		    local11 += constant22
		     += Enum
		    local11 += 328
		    local11 += constant22

		    INSN_181C18916:
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local19 = 0

		    if (local11 == 0)
                goto INSN_181C189EA
            endif
		    System.Enum input2 = this.input

		    System.Boolean boolean = input2.HasFlag(local11) //(Enum flag)

		    if (boolean != False)
		        this.<>2__current = local11
		        this.<>1__state = 1
		        System.Int64 local23 = 1

		        INSN_181C1898F:

		        this.<>m__Finally1()
		        this.<>7__wrap1 = local11
		        ulong local26 = 0
		    else
		        ulong local27 = 0

		        .System.IDisposable.Dispose()

		        if (constant36 != 0)
                    goto INSN_181C189FD
                endif
		    endif
            
		    return local27
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_181C189EA:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_181C189FD:



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTileCollisionSystem/<GetFlags>d__5
	System.Void <>m__Finally1()
		this.<>1__state = 4294967295

		if (IDisposable != 0)
		    ulong local2 = 0

		    if (local2 < )
		        local2 += local2

		        if ( == IDisposable)
                    goto INSN_181C18BEA
                endif
		        local2 += 1
		    endif
            

		    [instruction error - managed method being called is null]
		    return
		endif
        
		return

		INSN_181C18BEA:
		 += IDisposable
		 += 312
		 += 

		[instruction error - managed method being called is null]
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTileCollisionSystem/<GetFlags>d__5
	System.Enum System.Collections.Generic.IEnumerator<System.Enum>.get_Current()
		System.Enum <>2__current = this.<>2__current
		return <>2__current



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTileCollisionSystem/<GetFlags>d__5
	System.Void System.Collections.IEnumerator.Reset()
		System.NotSupportedException notSupportedException = new System.NotSupportedException()

		notSupportedException..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTileCollisionSystem/<GetFlags>d__5
	System.Object System.Collections.IEnumerator.get_Current()
		System.Enum <>2__current = this.<>2__current
		return <>2__current



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTileCollisionSystem/<GetFlags>d__5
	System.Collections.Generic.IEnumerator`1<System.Enum> System.Collections.Generic.IEnumerable<System.Enum>.GetEnumerator()

		if (this.<>1__state == -2)
		    System.Int32 <>l__initialThreadId = this.<>l__initialThreadId
		    ulong local2 = 0

		    System.Int32 currentManagedThreadId = System.Environment.CurrentManagedThreadId

		    if (<>l__initialThreadId == currentManagedThreadId)
		        this.<>1__state = 0
		    else
		        ProjectM.ShowTileCollisionSystem/<GetFlags>d__5 enumeratorInstance = new ProjectM.ShowTileCollisionSystem/<GetFlags>d__5()

		        enumeratorInstance..ctor()
		        ulong local6 = 0
		        enumeratorInstance.<>1__state = 0

		        System.Int32 currentManagedThreadId2 = System.Environment.CurrentManagedThreadId
		        enumeratorInstance.<>l__initialThreadId = currentManagedThreadId2
		    endif
            
		    System.Enum <>3__input = this.<>3__input
		    enumeratorInstance.input = <>3__input
		    return enumeratorInstance
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTileCollisionSystem/<GetFlags>d__5
	System.Collections.IEnumerator System.Collections.IEnumerable.GetEnumerator()

		if (this.<>1__state == -2)
		    System.Int32 <>l__initialThreadId = this.<>l__initialThreadId
		    ulong local2 = 0

		    System.Int32 currentManagedThreadId = System.Environment.CurrentManagedThreadId

		    if (<>l__initialThreadId == currentManagedThreadId)
		        this.<>1__state = 0
		    else
		        ProjectM.ShowTileCollisionSystem/<GetFlags>d__5 enumeratorInstance = new ProjectM.ShowTileCollisionSystem/<GetFlags>d__5()

		        enumeratorInstance..ctor()
		        ulong local6 = 0
		        enumeratorInstance.<>1__state = 0

		        System.Int32 currentManagedThreadId2 = System.Environment.CurrentManagedThreadId
		        enumeratorInstance.<>l__initialThreadId = currentManagedThreadId2
		    endif
            
		    System.Enum <>3__input = this.<>3__input
		    enumeratorInstance.input = <>3__input
		    return enumeratorInstance
		    throw new System.NullReferenceException()


