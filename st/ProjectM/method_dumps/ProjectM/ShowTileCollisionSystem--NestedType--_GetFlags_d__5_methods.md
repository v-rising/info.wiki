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
            
		    . = 4294967295

		    if (IDisposable != 0)
		    endif
            

		    if (constant4 != 0)
                goto INSN_184727B7F
            endif
		endif
        
		return

		INSN_184727B7F:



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

		    if (<>1__state != 0)
		        System.Collections.IEnumerator <>7__wrap12 = this.<>7__wrap1

		        if (local11 < local15)
		            local11 += local11
		            local11 += 1
		        endif
                
		          = <>1__state.

		        if (<>1__state != 0)
                    goto INSN_1847278DE
                endif
		         += Enum
		        <>1__state += 328
		        <>1__state += constant20

		        INSN_1847278DE:
		        //UNKNOWN CLASS OFFSET READ HERE
		        ulong local18 = 0

		        if (<>1__state == 0)
                    goto INSN_1847279F5
                endif
		        System.Enum input2 = this.input

		        System.Boolean boolean = input2.HasFlag()

		        if (boolean != False)
		            this.<>2__current = <>1__state
		            this.<>1__state = 1
		            System.Int64 local22 = 1
		        else
		            this.<>1__state = 4294967295

		            if (IDisposable != 0)
		            endif
                    
		            this.<>7__wrap1 = local11
		            ulong local26 = 0
		        else
		            ulong local27 = 0

		            .System.IDisposable.Dispose()

		            if (constant39 != 0)
                        goto INSN_184727A08
                    endif
		        endif
                
		        return local27
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_1847279F5:
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_184727A08:



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTileCollisionSystem/<GetFlags>d__5
	System.Void <>m__Finally1()
		this.<>1__state = 4294967295

		if (IDisposable != 0)
		endif
        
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


